---
title: "A Frame Is a Distributed Systems Problem"
slug: "a-frame-is-a-distributed-systems-problem"
subtitle: "A DOM mutation is only the beginning. Follow Chromium's rendering pipeline across main-thread lifecycle work, display lists, raster workers, compositor frames and the GPU—and learn where frame time actually goes."
category: "Browser Internals"
description: "A senior-level deep dive into modern browser rendering: style and layout invalidation, paint chunks, property trees, rasterisation, compositor scheduling, frame deadlines, forced synchronous layout and practical DevTools investigations."
date: "2026-12-27"
readingTime: 25
tags: [browsers, chromium, rendering, performance, compositor, css, javascript, gpu]
---

A developer changes one CSS property and expects the browser to show a new pixel. It sounds like a local operation: mutate a style, redraw an element, present the result.

In a modern browser, that mental model is dangerously incomplete. The mutation may invalidate computed style for a subtree, alter geometry for neighbouring elements, invalidate display-list records, schedule raster work on worker threads, produce a compositor frame, cross a process boundary, and finally be aggregated with frames from other renderer processes before the GPU draws anything.

The browser is not simply painting a DOM tree. It is coordinating a collection of partially independent pipelines that transform document state into a frame under a deadline.

That makes rendering surprisingly similar to a distributed systems problem:

- work is split into stages with explicit inputs and outputs;
- stages run on different threads and sometimes different processes;
- intermediate results can be cached and reused;
- invalidation propagates when an assumption becomes stale;
- work can be deferred, skipped or coalesced;
- a frame can miss its deadline even when each individual stage looks reasonable.

This article uses Chromium's RenderingNG architecture as a concrete implementation to explain the broader browser concepts. Other engines have different internal designs, so treat Chromium's data structures and stage names as an implementation tour, not a web-platform guarantee.

## 1. The output is a frame, not a DOM tree

The DOM is a semantic and interactive representation of a document. It is not the structure the GPU consumes.

A browser must turn document state into something that can be drawn. At a high level, a page update can involve:

1. JavaScript and user-agent changes to document state.
2. Style resolution: determine the computed CSS values.
3. Layout: calculate fragment geometry.
4. Pre-paint: update paint properties and determine what must be invalidated.
5. Paint: produce drawing commands.
6. Rasterisation: turn drawing commands into pixel tiles.
7. Compositing: combine layers, transforms, clips and effects.
8. Presentation: submit the resulting frame for display.

The stages are not necessarily executed in that simple serial order on every update. A transform animation may reuse existing rasterised content and update only compositor property trees. A text change may require style, layout, paint and raster. Scrolling can update compositor state without running page JavaScript first.

Chromium's [RenderingNG architecture](https://developer.chrome.com/docs/chromium/renderingng-architecture) makes this explicit: rendering is a pipeline of stages, each with defined artefacts, and stages can be skipped when the required inputs have not changed.

The first important distinction is between **document state** and **rendering state**. The DOM and CSS describe what the page means and how it should look. Layout fragments, paint chunks, property trees, raster tiles and compositor frames are derived representations optimised for producing pixels.

## 2. Invalidation is the real cost of a mutation

Consider three changes:

```js
element.style.transform = "translateX(20px)";
element.style.backgroundColor = "tomato";
element.style.width = "400px";
```

All three change the visible result. They do not necessarily trigger the same amount of work.

A transform can often be represented as a change to a composited transform property. If the element already has suitable raster content and is independently composited, the browser may update the transform without recalculating layout or repainting the element.

A background colour normally changes painted output. Geometry can remain the same, but the browser must update drawing commands and raster output for the affected area.

A width change can alter the element's own geometry and the geometry of descendants and siblings. It may require layout, then paint invalidation and raster work.

This is why the familiar advice to animate `transform` and `opacity` is useful but incomplete. It is not a magic property list. The actual question is: **which derived artefacts become invalid when this value changes?**

### Style invalidation

The browser does not recompute every style from scratch for every mutation. Style engines maintain dependency information and can limit recalculation to affected elements and descendants.

Selectors make invalidation interesting. A change to a class on one element may affect rules matching that element, descendants, ancestors through relational selectors such as `:has()`, or siblings depending on the selectors involved. The browser has to maintain correctness while avoiding a full-document recascade.

Style recalculation cost therefore depends on more than the number of changed declarations. DOM size, selector dependencies, inherited values, custom properties and the shape of the affected subtree all matter.

### Layout invalidation

Layout determines fragment geometry: sizes, positions, line boxes, fragmentation and relationships between boxes. A width change can alter line wrapping; line wrapping changes block height; that moves everything below it.

The browser's layout engine uses constraints and cached results to avoid recomputing unaffected regions. But dependencies can cross apparent component boundaries. A change in one column can alter the height of a row, which changes the position of content in another column.

This is one reason component boundaries in React or another UI framework do not automatically correspond to layout boundaries in the browser. A component can render independently while its boxes remain geometrically coupled to the rest of the document.

### Paint invalidation

Paint records describe what should be drawn, not the final pixels. Chromium's pipeline uses display lists and paint chunks as intermediate representations. When a change occurs, the engine tries to invalidate only the affected drawing records and raster regions.

A large shadow, filter, clip or overlapping element can make the affected visual region larger than the DOM node that changed. A small text change can invalidate a substantial area if it changes line wrapping or the geometry of neighbouring content.

The cost is driven by the invalidation region and the work needed to reconstruct it—not merely by the number of DOM nodes modified.

## 3. Layout fragments are not DOM elements

A common debugging mistake is to assume one DOM element maps to one layout object and one painted rectangle.

That is not a reliable model.

An element can generate multiple fragments because of line breaking, multicolumn layout, paged media or fragmentation across containers. Some DOM nodes generate no box at all. Anonymous layout boxes can exist without a corresponding DOM element. Inline content can be split across lines and produce multiple fragments.

Chromium's LayoutNG architecture uses an immutable fragment tree as a key layout output. The tree represents the result of layout constraints rather than mirroring the DOM one-to-one.

Why does that matter?

Because the browser can reason about layout output as a snapshot. A layout pass produces fragments; later stages consume those fragments. This separation makes it easier to cache results, reason about invalidation and avoid mixing mutation of the DOM with every downstream rendering operation.

It also explains why a DOM inspector is not a complete picture of layout. When debugging geometry, inspect actual client rectangles, line boxes where available, and the browser's layout tooling rather than assuming a single element has one rectangle.

Try this:

```js
const element = document.querySelector(".multicolumn");
console.table(
  [...element.querySelectorAll("span")].map((node) => ({
    text: node.textContent,
    rects: node.getClientRects().length,
    bounds: node.getBoundingClientRect().toJSON(),
  }))
);
```

An inline element can have multiple client rects while its bounding rectangle encloses them all. The distinction is visible in the platform API because layout fragments are not necessarily a single box.

## 4. Paint is a display list, not a bitmap

The word “paint” encourages the idea that the browser immediately fills a bitmap. In Chromium, paint is better understood as producing a description of drawing operations.

A display list may describe operations such as:

- draw a background;
- draw a border;
- draw glyphs;
- draw an image;
- apply a clip;
- apply an effect;
- draw content in a particular order.

The browser can then rasterise those commands into tiles. Rasterisation is the conversion of drawing instructions into pixel data.

Separating display-list generation from rasterisation is valuable. The main thread can build or update the representation of what needs drawing, while raster work is distributed across worker threads and GPU-related infrastructure. The browser can also reuse existing tiles when only a small region changes.

The distinction matters in performance traces. A slow paint record and slow raster tasks are different problems:

- Expensive paint recording may point to complex display-list construction, invalidation or main-thread work.
- Expensive rasterisation may point to large painted areas, filters, images, text, scale factors or GPU/CPU raster pressure.

A page can have modest JavaScript time and still miss frames because raster work cannot finish in time.

## 5. Property trees separate effects from content

Modern compositing is not simply “put every element on a GPU layer”. Chromium maintains property trees describing visual relationships such as transforms, clips, effects and scrolling.

Think of these as separate hierarchies:

- **Transform tree:** how coordinate spaces are transformed.
- **Clip tree:** which regions constrain drawing.
- **Effect tree:** opacity, filters, blend modes and related effects.
- **Scroll tree:** scroll nodes and offsets.

These properties are not baked into every display-list command as absolute coordinates. Separating them allows the browser to change a transform or scroll offset without rebuilding all the content underneath.

For example, when a user scrolls a composited scroller, the browser may update a scroll node and composite existing tiles at a different offset. It does not need to ask JavaScript to rewrite every descendant's position.

This is one of the key ideas behind smooth scrolling when the main thread is busy: input handling and compositor updates can sometimes progress independently of the page's JavaScript execution.

The property-tree model also explains why compositing is more subtle than a CSS element acquiring a “layer”. The browser needs to preserve ordering, clipping, effects and coordinate spaces across the entire rendered scene.

See Chromium's [RenderingNG data structures](https://developer.chrome.com/docs/chromium/renderingng-data-structures) for the implementation-level view.

## 6. The compositor is a separate scheduling domain

A modern Chromium renderer has a main thread and a compositor thread, with additional workers for rasterisation and other tasks. The browser process and Viz service also participate in producing the final frame.

A simplified view:

```text
Renderer main thread
  DOM / JS / style / layout / paint
              |
              | commit display list + property trees
              v
Renderer compositor thread
  layerise / manage frame state / schedule
              |
              | raster tasks
              v
Raster workers / GPU resources
              |
              | compositor frame
              v
Viz service
  aggregate surfaces / schedule draw
              |
              v
GPU + display presentation
```

This is deliberately simplified. Chromium's real architecture has more components, frame sinks, surfaces, scheduling paths and synchronisation. The important architectural property is that the main thread is not the only place where rendering-related work happens.

A CSS transform animation can often be advanced by the compositor thread using already prepared content. A scroll gesture can sometimes be handled without waiting for the main thread to process every input event. But a change that requires new layout or paint must involve the renderer's main-thread lifecycle.

### Why this resembles a distributed system

Each stage consumes an artefact produced by another stage. The compositor cannot safely draw a new frame from an arbitrary half-updated mixture of state. The browser has to coordinate commits and activation so that the frame uses a coherent set of properties and content.

Raster tasks can finish asynchronously. A compositor frame may reference resources that are not all ready at the same instant; synchronisation mechanisms ensure that drawing does not use unfinished resources. Chromium's architecture documentation describes this interaction between renderer compositors, Viz, raster work and frame aggregation.

The analogy with distributed systems is useful, but do not take it literally: these components share a machine and use specialised IPC, task scheduling and GPU APIs. The point is the coordination problem, not that every rendering stage is a network service.

## 7. Frame deadlines: 16.67 ms is not a budget for your JavaScript

At 60 Hz, a display refresh interval is about 16.67 ms. At 120 Hz it is about 8.33 ms. At 144 Hz it is about 6.94 ms.

It is tempting to conclude that JavaScript has 16.67 ms to run. It does not.

The frame must account for input processing, animation updates, style, layout, paint, raster availability, compositing, GPU submission and display presentation. Some work overlaps, and some work is reused from previous frames, but the whole pipeline must meet the relevant presentation deadline.

A main-thread task that takes 12 ms can be disastrous on a 120 Hz display even if it seems acceptable on a 60 Hz desktop. Conversely, a 20 ms task does not necessarily mean every frame is lost if it runs outside the critical path or the compositor can continue presenting existing content.

This is why “long task” and “missed frame” are related but not identical concepts. Long tasks are useful evidence of main-thread blocking. Frame presentation is an end-to-end outcome.

### requestAnimationFrame is a scheduling hook, not a paint-complete callback

`requestAnimationFrame()` asks the browser to call a callback before a repaint. It is a one-shot request. The callback timestamp is intended for time-based animation progress, and callbacks are generally aligned with the display refresh rate.

It does not mean the browser has painted the DOM when the callback returns. The callback runs as part of the rendering update before the browser proceeds through the relevant rendering work.

Use elapsed time, not “one unit per callback”:

```js
let previous;

function animate(timestamp) {
  if (previous === undefined) previous = timestamp;

  const deltaSeconds = (timestamp - previous) / 1000;
  previous = timestamp;

  position += velocity * deltaSeconds;
  element.style.transform = `translateX(${position}px)`;

  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

This avoids making animation speed depend on whether the display runs at 60, 120 or 144 Hz. In production, also handle long pauses and hidden tabs sensibly; browsers commonly pause animation callbacks in background documents.

See [MDN's requestAnimationFrame documentation](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame).

## 8. Forced synchronous layout: when your read becomes a write barrier

One of the most expensive patterns in UI code is alternating style writes and layout-dependent reads.

```js
for (const item of items) {
  item.style.width = "200px";
  console.log(item.offsetHeight);
}
```

After the style write, the browser may mark style or layout data dirty. Reading `offsetHeight` requires a current layout value. If the browser cannot answer from valid cached data, it must synchronously perform the pending style and layout work before returning the measurement.

Repeat this pattern many times and the browser can be forced into repeated layout passes.

This is commonly called layout thrashing.

The better approach is to separate writes and reads:

```js
for (const item of items) {
  item.style.width = "200px";
}

const heights = items.map((item) => item.offsetHeight);
```

Now the browser has an opportunity to batch invalidations and perform layout once before the measurements.

This is not a guarantee that only one layout pass occurs—the page's other code and lifecycle work still matter—but it removes the avoidable write/read/write/read pattern.

A useful engineering rule is to treat layout-dependent reads as synchronisation barriers. They can force the browser to bring derived geometry up to date now rather than at its normal rendering opportunity.

Common forcing reads include:

- `offsetWidth`, `offsetHeight`, `offsetTop` and related geometry properties;
- `getBoundingClientRect()`;
- `getComputedStyle()` for properties whose computed value requires style or layout resolution;
- some scroll and range measurement APIs.

The exact forcing conditions depend on what has been invalidated. A read is not intrinsically expensive; a read after a mutation that dirtied required state is the dangerous combination.

## 9. Compositor-friendly does not mean free

The advice to prefer `transform` and `opacity` is often repeated as if those properties have zero cost. They do not.

A transformed element may need its own composited content. That can increase GPU memory usage because raster tiles must be stored. Large layers at high device-pixel ratios can consume substantial memory.

For a layer of CSS dimensions (w 	imes h), device pixel ratio (d), and 4 bytes per pixel, a rough uncompressed surface estimate is:

[
M approx w 	imes h 	imes d^2 	imes 4
]

A 1000 × 1000 CSS-pixel surface at device pixel ratio 3 would represent roughly 36 MB of uncompressed pixel data for one full surface, before tiling, buffering, formats and implementation overhead. Real allocation is more complicated, but the scaling is instructive.

Adding `will-change: transform` to hundreds of elements can therefore make performance worse. It may encourage the browser to retain or allocate compositing resources that are not useful.

The right strategy is not “promote everything”. It is to identify a real animation or interaction bottleneck, test whether compositing removes main-thread work, and verify that memory and layer count remain reasonable.

A compositor-only animation also cannot make newly required content appear without main-thread work. If an animation changes the geometry of content that has not been laid out, or requires paint invalidation, the main thread remains involved.

## 10. content-visibility and the economics of not rendering

One of the most powerful rendering optimisations is to avoid doing work for content that is not currently needed.

The CSS property `content-visibility: auto` allows the browser to skip rendering work for off-screen content in supported cases. Combined with `contain-intrinsic-size`, it can provide an estimated size so that the browser can preserve scroll geometry without fully laying out the skipped subtree.

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 700px;
}
```

This is not the same as `display: none`. The content remains in the document and can become rendered when it approaches the viewport. It is also not a free pass: the browser still has to manage containment, estimated sizes, accessibility and the eventual activation of content.

The deeper connection is to lazy evaluation. If a section is not needed to produce the current viewport, defer expensive work until it becomes relevant. This is a rendering version of demand-driven computation.

Be careful with intrinsic-size estimates. If the real section height differs substantially, scroll position and scrollbar geometry can shift as the browser activates the content. For long articles, lists and dashboards, choose estimates that are reasonably representative or test the visual consequences.

## 11. A practical investigation: find the stage that missed the frame

When an interface feels janky, do not start by rewriting React components or adding `will-change`. First determine which stage is consuming time.

### Step 1: Record the interaction

Open Chrome DevTools, select the Performance panel and record the interaction that produces the jank. Use the frame track and main-thread activity to identify long tasks, style recalculation, layout, paint and raster activity.

The exact labels vary by browser version, but the questions remain:

- Is the main thread blocked by JavaScript?
- Is style recalculation broad or repeated?
- Is layout happening more often than expected?
- Is paint invalidation covering a large region?
- Are raster tasks taking too long?
- Is the compositor missing frame deadlines or waiting for resources?

### Step 2: Look for forced layout

Expand main-thread tasks and inspect layout events. If layout appears immediately after JavaScript reads geometry, inspect the call stack. A forced reflow warning is a strong clue that script is asking for layout while the page is dirty.

Refactor repeated writes and reads into phases. Batch DOM changes, then perform measurements, then apply any follow-up writes.

### Step 3: Separate paint from raster

Use paint flashing and layer inspection to understand which regions are being invalidated and which elements are composited. If the main thread is quick but raster work is heavy, look for large images, expensive filters, shadows, large invalidation regions and high device-pixel ratios.

### Step 4: Compare main-thread and compositor behaviour

Try an animation that changes `left` and compare it with one that changes `transform`. Keep the visual distance and duration comparable. Record both.

The point is not to prove that transform is always faster. It is to observe which pipeline stages each version triggers in your browser, on your hardware and with your page's actual layer structure.

### Step 5: Test at realistic refresh rates and device classes

A desktop at 60 Hz can hide problems that become obvious on a 120 Hz phone. CPU throttling helps reveal main-thread sensitivity, but it does not perfectly model a slower GPU, memory bandwidth or thermal constraints.

Measure on representative devices and use field metrics as well as lab traces.

## 12. What the browser performance metrics can and cannot tell you

The rendering pipeline connects directly to user-facing metrics, but the metrics are not interchangeable.

- **Interaction to Next Paint (INP)** measures interaction responsiveness across the page's lifetime, including input delay, processing time and presentation delay. A slow rendering update can increase the presentation portion even when event-handler JavaScript is quick.
- **Largest Contentful Paint (LCP)** is concerned with when the largest relevant content is rendered. Rendering work can delay it, but network and resource discovery often dominate.
- **Cumulative Layout Shift (CLS)** measures unexpected layout movement, not rendering speed. A page can be fast and still shift badly.
- **Long tasks** identify main-thread tasks that exceed the relevant threshold. They are useful diagnostic signals, not a complete frame-time metric.

The [web.dev rendering performance guide](https://web.dev/articles/rendering-performance) explains the practical pixel pipeline and why the properties you change affect the work required to produce a frame. For current responsiveness guidance, use the [INP documentation](https://web.dev/articles/inp).

## 13. Misconceptions worth deleting from code reviews

### "The browser paints the DOM"

No. The DOM is one input. Layout fragments, display lists, raster tiles, property trees and compositor frames are derived representations.

### "GPU means fast"

No. GPU work can be bottlenecked by raster complexity, texture memory, uploads, synchronisation, overdraw or device constraints. Moving work to the GPU can simply move the bottleneck.

### "Transform never causes layout"

Changing a transform normally does not affect normal-flow layout geometry. But it can affect overflow, hit testing, stacking and compositing behaviour. Other changes made alongside it may still trigger layout.

### "requestAnimationFrame means the frame has been drawn"

No. It schedules a callback before a repaint. It does not promise that the pixels have reached the display when the callback finishes.

### "One DOM node means one rectangle"

No. Fragmentation and inline layout can produce multiple fragments. Use the geometry APIs with that in mind.

### "A composited layer is always an optimisation"

No. Layers have memory and management costs. Layer promotion should be measured, not sprayed across the stylesheet.

## 14. The wider lesson: rendering is incremental computation

The browser's rendering architecture is a sophisticated example of incremental computation.

The document is the source state. Style, layout and paint are derived values. The engine tracks dependencies, caches intermediate representations and invalidates only the work that may have become stale. The compositor can reuse prepared content while changing properties that do not require rebuilding it.

This is the same broad design problem encountered in build systems, spreadsheets, reactive frameworks, database materialised views and incremental compilers:

1. A source value changes.
2. The system knows which derived values depend on it.
3. It invalidates the affected portion of the dependency graph.
4. It recomputes only what is necessary.
5. It publishes a coherent result.

The hard part is dependency tracking. Too little invalidation produces stale output. Too much invalidation is correct but expensive. The browser has spent decades finding the balance between those failure modes.

For application developers, the practical consequence is that performance work should focus on invalidation boundaries and pipeline stages, not just the number of React renders or DOM mutations.

A component can render once and still trigger expensive layout. A script can run quickly and still force synchronous geometry calculation. A transform can animate smoothly on the compositor while a separate main-thread task blocks interaction. A page can have a fast main thread and still miss frames because raster work is late.

## Takeaways

- A DOM mutation is an input to rendering, not the final drawing operation.
- Style, layout, paint, raster and compositing are distinct stages with different costs.
- Browser engines use invalidation and cached intermediate representations to avoid rebuilding everything.
- Layout fragments, paint chunks, property trees and compositor frames are not one-to-one mirrors of DOM nodes.
- Main-thread JavaScript is only one part of the frame deadline.
- Geometry reads after style writes can force synchronous layout; batch reads and writes.
- Compositor-friendly properties reduce some main-thread work, but layers consume memory and are not free.
- The best optimisation is often to avoid rendering work that is not currently needed.
- Use a performance trace to identify the stage that is actually late before changing architecture or CSS.

A browser frame is the output of a coordinated pipeline. Once you understand the pipeline, “the page is janky” stops being a vague frontend complaint and becomes a question you can investigate stage by stage.

## Primary references

- [Chromium: RenderingNG architecture](https://developer.chrome.com/docs/chromium/renderingng-architecture) — stages, threads, frame flow and Viz.
- [Chromium: RenderingNG data structures](https://developer.chrome.com/docs/chromium/renderingng-data-structures) — fragment trees, property trees, display lists and compositor frames.
- [web.dev: Rendering performance](https://web.dev/articles/rendering-performance) — the practical pixel pipeline and property costs.
- [MDN: requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame) — callback timing and animation scheduling.
- [MDN: How browsers work](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work) — style, layout, paint and compositing in the wider browser lifecycle.
- [web.dev: Interaction to Next Paint](https://web.dev/articles/inp) — measuring interaction responsiveness.

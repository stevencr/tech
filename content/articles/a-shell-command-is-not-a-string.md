---
title: "A Shell Command Is Not a String"
slug: "a-shell-command-is-not-a-string"
subtitle: "Follow shell source through grammar, expansion, file-descriptor wiring and execve—and understand why quoting, arrays and pipelines are really about preserving structure."
category: "Shells & Unix Internals"
description: "A senior-level investigation of shell parsing and execution: tokenisation, quoting, expansion order, argv construction, redirection ordering, fork/exec, pipeline lifetime, environment inheritance and injection-resistant command construction."
date: "2027-01-02"
readingTime: 24
tags: [shells, bash, unix, linux, processes, file-descriptors, security]
---

# A Shell Command Is Not a String

Consider this line:

~~~bash
grep -n "$needle" "$file" | sort -t: -k1,1n > "$output"
~~~

It looks like a string naming a command. It is not. It is a small program in a language with a grammar, lexical rules, expansion semantics, control-flow operators, redirections and process-launch behaviour.

The shell does not simply split on spaces and hand the result to the operating system. It first decides which characters are syntax, which words are quoted, which parts are expandable, which words become arguments, and which file descriptors must point where. Only after those decisions does it invoke a builtin, function or external program.

That distinction explains a surprising number of production failures:

- a filename containing spaces becomes several arguments;
- a wildcard expands into files you did not intend;
- a variable containing shell metacharacters is harmless in one context and executable syntax in another;
- a pipeline appears to succeed even though its first command failed;
- a process waits forever because one write end of a pipe is still open somewhere;
- a command works interactively but behaves differently in a script;
- a security review finds that a supposedly quoted command is still injection-prone.

The useful mental model is this:

> A shell transforms source text into a syntax tree, then into words and redirections, then into process and file-descriptor operations. The kernel ultimately receives argument vectors and environment strings—not the original command line.

We will use Bash for concrete expansion details and POSIX interfaces for the process model. Other shells differ in extensions and some edge semantics; do not assume every Bash feature exists in sh, dash, BusyBox ash or zsh.

## 1. The shell is a language implementation

A shell has to recognise operators such as:

~~~text
;  &&  ||  |  (  )  {  }  >  >>  <  <<  &
~~~

But these characters are only operators when they occur in syntactic contexts where the grammar says they are operators.

Compare:

~~~bash
printf '%s\n' "a|b"
printf '%s\n' a\|b
printf '%s\n' a | b
~~~

The first two pass a literal pipe character as data. The third creates a pipeline. A naïve whitespace tokenizer cannot tell the difference.

Shell parsing is context-sensitive in practical ways. The meaning of a token can depend on whether the parser is expecting a command name, an assignment, a redirection target, a reserved word or the end of a compound command. Here-documents add another twist: the parser recognises the delimiter while parsing, then consumes subsequent lines according to the here-document rules.

The parser therefore cannot be replaced by command.split(" ").

### Syntax before expansion

A crucial security and correctness property is that ordinary parameter expansion does not cause the resulting characters to be reparsed as shell grammar.

For example:

~~~bash
payload='; touch /tmp/owned'
printf '%s\n' "$payload"
~~~

The semicolon is data. It does not suddenly become a command separator after expansion.

That is different from explicitly asking the shell to parse generated text:

~~~bash
eval "printf '%s\n' $payload"
~~~

eval concatenates its arguments and asks the shell to parse and execute the result as shell source. The data has crossed back into the code domain. This is the core of many shell-injection vulnerabilities.

There are other features that deliberately invoke parsing too: bash -c, sourced files, and command strings passed to remote shells. Treat those as code-execution boundaries, not as safer ways to pass arguments.

## 2. Words are structured before they become strings

The shell's internal representation of a word must retain quoting information. Consider:

~~~bash
name="Ada Lovelace"
printf '<%s>\n' $name
printf '<%s>\n' "$name"
~~~

In the first command, the unquoted expansion is eligible for word splitting and pathname expansion. With the usual IFS settings, it becomes two arguments: Ada and Lovelace.

In the second, the quoted expansion remains one argument containing a space.

The quotes are not passed to printf. They are syntax that controls how the shell constructs the argument vector.

This is why the phrase “put quotes around the string” is an incomplete explanation. Quoting preserves a word boundary. It does not add quote characters to the value.

### The expansion pipeline

Bash documents a specific expansion order. In broad terms:

1. Brace expansion.
2. Tilde expansion.
3. Parameter expansion, arithmetic expansion and command substitution.
4. Word splitting.
5. Pathname expansion.
6. Quote removal.

Process substitution is an additional Bash feature on supported systems. The exact rules are more detailed than this summary, especially for arrays, quoted contexts and assignment words.

The order matters. An unquoted parameter expansion can produce characters that later participate in word splitting and globbing. A quoted expansion suppresses those transformations for that expansion.

Try:

~~~bash
value='*.log'
printf '<%s>\n' $value
printf '<%s>\n' "$value"
~~~

If the current directory contains matching log files, the first form may expand to multiple path arguments. The second passes the literal asterisk pattern and suffix as one argument.

A shell variable is not a magical safe string. It is a value that will be interpreted according to the syntactic context in which it is expanded.

### Empty is not the same as absent

These commands are different:

~~~bash
tool
tool ""
tool "$possibly_empty"
~~~

The second command passes one empty argument. The third also passes one argument if the variable is unset or empty, because the quotes preserve the word. The first passes no such argument.

That distinction matters to programs whose options and positional parameters have meaning based on argument count.

### The special case of "$@"

For functions and scripts, positional parameters are not an ordinary scalar string. In Bash, quoted "$@" expands to one word per positional parameter, preserving each argument boundary, including empty arguments.

~~~bash
forward() {
    some_command "$@"
}
~~~

This is the canonical way to forward an argument vector.

By contrast, "$*" inside double quotes joins positional parameters into a single word using the first character of IFS. It destroys the original boundaries.

If a wrapper accepts arbitrary arguments, use "$@", not $*, not "$*", and not an unquoted $@.

## 3. Command substitution is a lossy transport

Command substitution runs a command and substitutes its standard output:

~~~bash
revision=$(git rev-parse --short HEAD)
~~~

Bash removes trailing newline characters from the captured output. Embedded newlines remain in the substitution result, but if the result is unquoted they may later be treated as IFS separators.

This makes command substitution useful for scalar text, but not a general-purpose transport for arbitrary byte sequences or line-preserving records.

For example:

~~~bash
files=$(find . -type f)
~~~

This is not a robust representation of a list of filenames. A filename may contain spaces, tabs and newlines. Newline-delimited output is ambiguous if newline is legal inside a filename.

Prefer a NUL-delimited interface where the producer and consumer support it:

~~~bash
find . -type f -print0 |
    while IFS= read -r -d '' file; do
        process_file "$file"
    done
~~~

Bash's read -d '' uses NUL as the delimiter. POSIX filenames cannot contain NUL, so it is an unambiguous record separator. For portability, check the target shell's read options; this exact form is Bash-oriented.

Another Bash option is process substitution with an explicit file descriptor, but it does not make a text format safe by itself.

### Why read needs both IFS and -r

A robust line-reading loop often looks like:

~~~bash
while IFS= read -r line || [[ -n $line ]]; do
    process_line "$line"
done < "$input"
~~~

- IFS= prevents leading and trailing IFS whitespace from being trimmed by read.
- -r prevents backslash processing.
- The final condition processes a last line that lacks a terminating newline.

This is not a generic binary-file reader. Shell variables cannot contain NUL bytes, and shell text processing is not the right abstraction for arbitrary binary data.

## 4. From words to argv: where the operating system enters

Once the shell has determined the command and its arguments, an external program is launched through an execution interface.

On Linux, the fundamental system call is execve:

~~~c
execve(path, argv, envp);
~~~

The kernel receives:

- a pathname identifying the executable;
- argv, a NULL-terminated array of pointers to argument strings;
- envp, a NULL-terminated array of environment strings, conventionally KEY=value.

There is no shell syntax in this interface. No quotes, pipes, glob patterns or variable expansions arrive as such. Those have already been interpreted by the shell.

The process image is replaced on successful execve; the call does not return. The process identity and many attributes survive, while the program's memory image is replaced. File descriptors not marked close-on-exec generally remain open.

A shell typically performs command lookup and process setup around this primitive. The exact launch strategy is an implementation detail: it may use fork plus execve, vfork, posix_spawn or other optimised paths depending on the shell and platform.

### PATH lookup is not performed by execve

The kernel's execve takes a path. It does not search the user's PATH.

Library interfaces such as execvp perform PATH search, and shells implement command lookup semantics of their own. Shell lookup also has to account for functions, builtins, hashed command locations and shell-specific rules.

~~~bash
command -v printf
type -a printf
~~~

These can tell you more than which printf. The command may resolve to a shell builtin rather than an external executable.

### Environment is not the same as shell state

A shell has variables, functions, options, traps, aliases, a working directory, a umask and open file descriptors. Only some of that state is represented in the environment passed to a new program.

An assignment preceding an external command usually creates an environment entry for that command:

~~~bash
MODE=diagnostic ./service
~~~

The assignment does not ordinarily persist in the parent shell after the command completes.

By contrast:

~~~bash
MODE=diagnostic
export MODE
./service
~~~

changes the shell's own variable state and exports it to subsequently launched children.

A shell function can see shell-local variables and functions that an external process cannot. The environment is a deliberately narrower interface.

## 5. Redirection is file-descriptor graph construction

A process normally starts with standard descriptors:

| Descriptor | Conventional meaning |
|---:|---|
| 0 | Standard input |
| 1 | Standard output |
| 2 | Standard error |

A redirection changes the descriptor table before the command runs.

~~~bash
program >out.txt 2>&1
~~~

The shell opens out.txt, connects descriptor 1 to it, then duplicates descriptor 1 onto descriptor 2. Both stdout and stderr now refer to the same open file description.

Reverse the order:

~~~bash
program 2>&1 >out.txt
~~~

Now stderr is first duplicated from the original stdout, and only then stdout is redirected to the file. Stderr still points at the original destination.

The operators are processed left to right. They are not a declarative set of final destinations.

### File descriptor versus open file description

A file descriptor is a small integer in a process's descriptor table. It refers to an open file description maintained by the kernel. The open file description carries state such as the current file offset and file status flags.

After dup2(1, 2), descriptors 1 and 2 refer to the same open file description. They share its file offset. They are not two independent opens of the same pathname.

The same distinction appears after fork: the child receives descriptor references to the same underlying open file descriptions. Parent and child can therefore share offsets and status flags.

### Redirection can fail before the program starts

Consider:

~~~bash
./important-command > /root/no-permission/output
~~~

The shell must establish the redirection. If opening the destination fails, the external command may never be executed.

This matters in scripts that assume a command ran because its name appears on the line. The shell's setup work is part of command execution and can fail independently.

### Redirection order can be a correctness property

For logging, a common pattern is:

~~~bash
command >"$log" 2>&1
~~~

For appending:

~~~bash
command >>"$log" 2>&1
~~~

For separating output streams, use separate destinations intentionally:

~~~bash
command >"$stdout_log" 2>"$stderr_log"
~~~

Do not assume that combining streams preserves a meaningful total ordering between writes from multiple threads inside the child process. The descriptor wiring is deterministic; the application's write interleaving may not be.

## 6. A pipeline is a set of processes joined by kernel objects

The shell operator | is syntax. A pipe is a kernel-managed byte stream with a read end and a write end.

For:

~~~bash
producer | transformer | consumer
~~~

the shell creates pipes and arranges descriptors so that:

- producer's stdout points to the first pipe's write end;
- transformer's stdin points to the first pipe's read end;
- transformer's stdout points to the second pipe's write end;
- consumer's stdin points to the second pipe's read end.

Each command normally runs in a separate process environment, though shells have special cases and optimisations for the final pipeline component. Bash's lastpipe option can affect whether the last command runs in the current shell when job control is disabled.

A pipeline is therefore not equivalent to capturing the first command's output into a variable and passing a string to the next command. It is a streaming connection with kernel buffering and backpressure.

### EOF is a reference-counting event

One of the most useful pipe facts is that a reader sees end-of-file only after every open file descriptor referring to the pipe's write end has been closed.

Imagine the consumer has read all currently buffered bytes. It calls read() again. If any process still holds a write descriptor, the read may block because more bytes could arrive. EOF is not delivered merely because the obvious producer exited.

This is why shells carefully close unused pipe ends in parent and child processes. A leaked duplicate write descriptor can make a pipeline hang forever.

The dual rule matters too: a writer gets SIGPIPE (or an EPIPE error if the signal is ignored or handled) when all read ends are closed. A command such as head can exit after consuming a few lines, causing an upstream producer to discover that nobody is reading anymore.

### Backpressure is built into the pipe

A pipe has finite capacity. When the buffer fills, a blocking writer waits until a reader consumes data. That is a primitive form of backpressure.

The pipe does not grow without bound to accommodate a fast producer. This is an important operational property: pipelines naturally couple producer throughput to consumer throughput, although buffering can absorb temporary differences.

It also means a pipeline can deadlock if processes wait on each other in an unfortunate descriptor or protocol arrangement. The same design concerns appear in network sockets, bounded channels and streaming systems.

## 7. Pipeline status is not a single obvious thing

By default, Bash reports the exit status of the last command in a pipeline:

~~~bash
false | true
echo "$?"
~~~

The status is zero, because true succeeded. The failure of the first command is not reflected in the pipeline's default status.

Bash's pipefail option changes the result to the status of the rightmost command in the pipeline that failed, or zero if all succeeded:

~~~bash
set -o pipefail
false | true
echo "$?"
~~~

This is usually a better default for automation, but it does not remove every ambiguity. If a consumer intentionally exits early, an upstream process may receive SIGPIPE. Under pipefail, that can make the pipeline non-zero even when the early exit was expected.

For diagnostics, Bash exposes the individual statuses in the PIPESTATUS array. Capture it immediately, because the next command overwrites it:

~~~bash
producer | filter | consumer
statuses=( "${PIPESTATUS[@]}" )
printf 'producer=%s filter=%s consumer=%s\n' "${statuses[0]}" "${statuses[1]}" "${statuses[2]}"
~~~

The lesson is to decide what success means for the whole pipeline. Is an early-closing consumer acceptable? Must every producer complete? Is a broken pipe an error or a normal cancellation signal? The shell cannot infer your application semantics.

## 8. Subshells and the disappearing variable

This often surprises people:

~~~bash
count=0
printf '%s\n' a b c |
while IFS= read -r item; do
    ((count += 1))
done
printf '%s\n' "$count"
~~~

In many shells, including Bash's normal pipeline behaviour, the loop executes in a subshell environment. The parent shell's count remains unchanged.

This is not a pipe bug. It is a process and shell-environment boundary.

In Bash, with job control disabled, shopt -s lastpipe can allow the final pipeline command to run in the current shell. But that is a Bash-specific behaviour and should not be assumed in portable scripts.

A Bash alternative is to redirect input into the loop rather than making the loop the final component of a pipeline:

~~~bash
count=0
while IFS= read -r item; do
    ((count += 1))
done < <(printf '%s\n' a b c)
~~~

That example uses Bash process substitution. For POSIX shell, use a temporary file or restructure the logic so that state does not need to escape a pipeline subshell.

## 9. Why command injection is fundamentally an argument-boundary problem

A frequent mistake in application code is to construct a shell command by concatenating user-controlled strings:

~~~js
exec("grep " + userPattern + " " + fileName);
~~~

The application is generating shell source. If either value contains shell syntax, the shell may interpret it as syntax rather than data.

The safer model is to avoid the shell and pass an argument vector directly:

~~~js
import { spawn } from "node:child_process";

const child = spawn("grep", ["-n", "--", userPattern, fileName], {
  shell: false,
  stdio: "inherit"
});
~~~

The array preserves argument boundaries. The -- tells many Unix command-line tools that subsequent arguments are operands rather than options, though this is a convention of the target program, not a universal kernel feature.

This removes shell parsing from the path. It does not automatically make every invocation safe: the selected executable, its option grammar, the file path, environment and working directory still matter. An attacker-controlled filename beginning with - can be interpreted as an option unless the program supports and receives an option terminator.

The same principle applies in Python:

~~~python
import subprocess

subprocess.run(
    ["grep", "-n", "--", pattern, filename],
    check=True,
    shell=False,
)
~~~

And in C, use an execve-family interface with a properly constructed argv array rather than building a string for system().

### When a shell is actually required

Sometimes shell features are the point: pipelines, globbing, redirections, compound commands or shell builtins. In that case, do not interpolate untrusted text into a shell program.

Prefer to keep the shell program fixed and pass values through a separate argument or environment channel where possible. For example, with Bash's -c, arguments after the command string become positional parameters:

~~~bash
bash -c 'printf "%s\n" "$1"' bash "$untrusted_value"
~~~

Here the fixed program reads the value from $1; the value is not inserted into the source being parsed.

This pattern is safer than string concatenation, but launching a shell at all increases complexity. If direct argv execution is sufficient, use it.

## 10. Environment and argument size are finite resources

Because execve receives argument and environment strings, they consume space during process creation. Linux imposes limits on the combined argument and environment data, with details tied to system configuration and stack limits. A very large environment or a command with thousands of long arguments can fail with E2BIG.

This becomes visible in build systems, CI jobs and deployment scripts that export huge JSON blobs or expand enormous file lists into one command.

A few practical rules:

- Do not put large datasets into environment variables.
- Do not assume a wildcard expansion can produce an unlimited argv.
- Use stdin, files, sockets or another streaming interface for large payloads.
- Use xargs or a program that reads a manifest when a tool requires multiple invocations.
- Remember that environment variables are inherited by child processes unless explicitly changed; avoid placing secrets in environments if the threat model includes process inspection, crash dumps or accidental logging.

The environment is a convenient process configuration mechanism, not a general-purpose database or message bus.

## 11. A practical inspection lab

The best way to understand shell execution is to observe the system calls rather than guess what the command “means”.

On Linux, strace can reveal process creation, descriptor duplication, opens and execution:

~~~bash
strace -f -e trace=process,desc,execve \
  bash -c 'printf "%s\n" one two | wc -l > /tmp/count'
~~~

Look for operations such as:

- pipe2 or pipe to create a pipe;
- clone, fork or vfork to create child execution contexts;
- dup2 or dup3 to wire standard descriptors;
- openat to open the redirection destination;
- execve to replace a child process image;
- close to release unused pipe ends.

Exact syscall sequences vary by shell version, libc, kernel and optimisation. A builtin may run inside the shell process and therefore produce no execve for that command. A shell may use a different process-creation path than the one shown in a textbook diagram.

### Inspect argv without ambiguity

A tiny helper can print each argument separately. In Python:

~~~python
import sys

for index, value in enumerate(sys.argv):
    print(index, repr(value))
~~~

Invoke it with quoted and unquoted expansions:

~~~bash
value='two words'
python3 show_args.py $value
python3 show_args.py "$value"
python3 show_args.py ""
python3 show_args.py "$@"
~~~

The output makes argument boundaries visible. This is a better debugging technique than printing a reconstructed command string, because reconstructing a string can hide the exact boundaries that matter.

### Trace a redirection-order difference

~~~bash
bash -c 'echo out; echo err >&2' >combined.log 2>&1
bash -c 'echo out; echo err >&2' 2>&1 >stdout.log
~~~

Inspect the terminal and files. The difference is not cosmetic: the shell performed descriptor operations in a different order.

## 12. Common misconceptions

**“The shell splits commands on spaces.”**  
No. It parses a language with quoting, operators, nested constructs, expansions and context-dependent token rules.

**“Quotes are passed to the program.”**  
Normally not. Quotes are shell syntax used to preserve word boundaries and suppress selected expansions.

**“A variable containing a semicolon runs another command.”**  
Not through ordinary expansion. It becomes syntax only if you explicitly reparse it, for example with eval or a shell command string.

**“Every command launches a process.”**  
No. Shell builtins and functions can run in the shell process. External commands generally require an execution operation, often in a child process.

**“execve searches PATH.”**  
No. It executes a path. PATH search is performed by a library wrapper or shell command lookup.

**“A pipe is just temporary text.”**  
No. It is a bounded kernel byte stream with descriptor lifetime, blocking, EOF and SIGPIPE semantics.

**“The pipeline succeeded because the final command returned zero.”**  
Not necessarily. Earlier commands may have failed. Decide whether pipefail and per-stage status inspection are needed.

**“Quoting makes a command safe.”**  
Quoting helps preserve a shell word. It does not validate an option, constrain a path, make a program safe, or protect a string that is later passed to eval.

## 13. Design rules for production scripts and tooling

The strongest practices follow directly from the execution model:

1. **Preserve argv structure.** Use arrays in Bash and argument arrays in application runtimes. Do not serialize an argument vector into a space-separated string.
2. **Quote expansions by default.** Use unquoted expansion only when you explicitly want splitting or globbing.
3. **Use NUL-delimited filenames.** Newline is legal in a Unix filename; NUL is not.
4. **Treat eval and shell command strings as code execution.** Keep generated data out of parsed source.
5. **Understand descriptor order.** Redirections are ordered operations, not a bag of settings.
6. **Close unused pipe ends.** EOF depends on all writers closing; SIGPIPE depends on all readers closing.
7. **Define pipeline success.** Consider pipefail, PIPESTATUS and expected early consumer exit.
8. **Keep large data out of argv and the environment.** Stream it or use files and other explicit channels.
9. **Inspect the actual boundary.** Print argv elements, inspect descriptors and use strace when the shell's behaviour is unclear.
10. **Know which shell you are writing for.** Bash arrays, process substitution, [[ ... ]], PIPESTATUS and many conveniences are not POSIX shell features.

## 14. The deeper connection: code and data need separate channels

Shell correctness is one instance of a much broader systems principle: **do not collapse structured data into an unstructured string and then attempt to recover the structure later.**

An argument vector is structured: each element has a boundary. A shell command string is source code: its boundaries are determined by a grammar and quoting rules. Converting argv to a string and reparsing it is not a neutral transformation.

The same issue appears in SQL string concatenation, dynamically generated regular expressions, HTML templating, URL construction, and serialization formats. Injection vulnerabilities occur when data is accidentally reinterpreted as code in a second language.

Unix gives processes a clean primitive for this boundary: execve(path, argv, envp). A shell adds a powerful language on top, but that power comes with parsing rules that must be understood.

Once you see a command line as a program that constructs argv, environment and descriptor graphs, shell behaviour becomes less mysterious. More importantly, the same model gives you a precise way to debug scripts, design wrappers and avoid injection bugs.

## Further reading

- [Bash Reference Manual: Shell Expansions](https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html)
- [Bash Reference Manual: Executing Commands](https://www.gnu.org/software/bash/manual/html_node/Executing-Commands.html)
- [Linux man-pages: execve(2)](https://man7.org/linux/man-pages/man2/execve.2.html)
- [Linux man-pages: pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html)
- [Linux man-pages: dup(2)](https://man7.org/linux/man-pages/man2/dup.2.html)
- [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)
- [Node.js child_process](https://nodejs.org/api/child_process.html)

---

**The takeaway:** a shell command is source code, not a string. The shell parses it, expands it into words, wires file descriptors and eventually crosses the process boundary with argv and envp. Preserve those structures, and a large class of shell bugs and injection vulnerabilities becomes much easier to prevent.

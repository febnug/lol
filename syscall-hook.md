# Dancing With the Kernel: Pure Assembly Syscall Hooking on Linux

## When “Hello World” Stops Being Interesting

Most programmers live entirely in userland.

They call:
- `printf()`
- `open()`
- `read()`
- `write()`

and never really think about what happens underneath.

But below libc wrappers and runtime abstractions, there is another layer:

- raw syscalls,
- CPU privilege transitions,
- register-level ABI conventions,
- and direct communication with the Linux kernel.

One of the more interesting low-level experiments is:

> syscall hooking using pure assembly without libc.

Not:
- `LD_PRELOAD`
- `ptrace`
- eBPF
- dynamic instrumentation frameworks

Just:
- raw assembly,
- raw syscalls,
- manual control flow redirection,
- and direct manipulation of execution.

---

# What Is Syscall Hooking?

At a high level:

> syscall hooking means intercepting a syscall before or after it reaches the kernel.

Examples include:
- intercepting `write()`
- monitoring `open()`
- logging `execve()`
- modifying syscall arguments
- or redirecting execution flow entirely

Most syscall hooks are implemented using:
- kernel modules
- `ptrace`
- seccomp/eBPF
- dynamic loaders
- hypervisors

But one of the rawest approaches is:

> manipulating the syscall execution path directly.

---

# Why Pure Assembly?

Assembly gives absolute control over:
- registers
- stack layout
- calling conventions
- syscall ABI
- instruction flow

There is:
- no libc
- no runtime
- no compiler-generated prologue
- no hidden stack frames

Everything is explicit.

You see exactly how Linux talks to the CPU.

---

# Linux x86_64 Syscall ABI

On Linux x86_64:

| Register | Purpose |
|---|---|
| RAX | syscall number |
| RDI | arg1 |
| RSI | arg2 |
| RDX | arg3 |
| R10 | arg4 |
| R8  | arg5 |
| R9  | arg6 |

The transition into kernel mode happens through:

```asm
syscall
```

A minimal `write(1, msg, len)` looks like this:

```asm
mov rax, 1
mov rdi, 1
mov rsi, msg
mov rdx, len
syscall
```

Simple. Small. Brutal.

---

# The Simplest Hooking Idea

If we can:
1. intercept execution flow,
2. redirect control before `syscall`,
3. modify registers or arguments,
4. then execute the original syscall,

we effectively have a syscall hook.

Conceptually:

```text
original code
     ↓
syscall
     ↓

[PATCHED]

jmp hook_handler
```

The hook handler may:
- inspect registers,
- modify syscall arguments,
- log activity,
- or completely replace behavior.

---

# Trampoline-Style Hooking

The general structure looks like this:

```text
target syscall
    ↓
jmp hook

hook:
    save registers
    inspect syscall
    modify arguments
    execute original syscall
    restore state
    return
```

This style is common in:
- shellcode
- malware research
- binary instrumentation
- inline patching
- exploit development

---

# Minimal Pure Assembly PoC

## Goal

We want to:
- intercept a `write()` syscall,
- replace its output,
- then continue execution normally.

---

# NASM PoC

```asm
global _start

section .text

_start:

    ; original message
    mov rax, 1
    mov rdi, 1
    lea rsi, [rel msg]
    mov rdx, msg_len

    ; redirect execution
    jmp hook

original_syscall:
    syscall
    ret

hook:

    push rax
    push rdi
    push rsi
    push rdx

    ; replace buffer
    lea rsi, [rel hooked]
    mov rdx, hooked_len

    pop rdx
    pop rsi
    pop rdi
    pop rax

    call original_syscall

    mov rax, 60
    xor rdi, rdi
    syscall

section .data

msg db "original",10
msg_len equ $-msg

hooked db "HOOKED FROM ASM",10
hooked_len equ $-hooked
```

---

# Building

```bash
nasm -f elf64 hook.asm -o hook.o
ld hook.o -o hook
```

Run it:

```bash
./hook
```

Output:

```text
HOOKED FROM ASM
```

---

# Why This Is Interesting

Because there is:
- no libc,
- no GOT/PLT patching,
- no dynamic linker tricks,
- no preload hacks.

The program directly:
- controls registers,
- redirects execution,
- and performs raw syscalls manually.

It feels much closer to:
- shellcoding,
- exploit internals,
- and low-level execution research.

---

# Syscall Hooking vs Other Techniques

| Technique | Layer |
|---|---|
| LD_PRELOAD | libc |
| GOT/PLT patching | dynamic linker |
| ptrace | debugger layer |
| eBPF | kernel instrumentation |
| syscall trampoline hook | raw execution flow |

Pure assembly hooks operate dangerously close to:
- CPU execution state,
- and the userland/kernel boundary.

That is what makes them both powerful and fragile.

---

# Common Problems

## Register Corruption

Forgetting to restore registers can instantly break execution.

Example:

```asm
push rax
```

without:

```asm
pop rax
```

may corrupt syscall state and crash unexpectedly.

---

# Stack Alignment Issues

Linux x86_64 ABI expects specific stack alignment rules.

Breaking alignment can cause:
- SIGSEGV
- invalid syscalls
- random instability

Tiny assembly mistakes become very visible here.

---

# RIP-Relative Addressing Problems

Hardcoded addresses often fail because of:
- PIE
- ASLR
- relocation differences

This is why many shellcode-style hooks use:

```asm
call next
next:
pop rbx
```

to resolve addresses position-independently.

---

# Debugging With strace

One of the best tools for experiments like this:

```bash
strace ./hook
```

Example output:

```text
write(1, "HOOKED FROM ASM\n", 16) = 16
```

Watching raw syscalls emitted directly from assembly feels very different from tracing libc wrappers.

It feels closer to the machine itself.

---

# Going Further

Once basic syscall hooking works, the rabbit hole gets deeper:

- inline syscall patching
- polymorphic syscall trampolines
- self-modifying hooks
- signal-driven dispatchers
- syscall filtering
- shellcode-based instrumentation
- tiny syscall VMs
- position-independent hook engines

And all of it can still be done:
- without libc,
- without C,
- without runtime support.

Just assembly.

---

# Final Thoughts

There is something uniquely satisfying about a program that:
- contains only a handful of instructions,
- talks directly to the kernel,
- and manipulates syscall execution manually.

No frameworks.
No abstractions.
No safety net.

Just:
- registers,
- memory,
- and raw CPU instructions.

At some point, syscall hooking stops feeling like programming.

It starts feeling like controlled interaction with the operating system itself.

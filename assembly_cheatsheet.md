# Learning 8086 Assembly Language — Cheat Sheet

> **Environment:** These notes primarily target 16-bit x86 real mode and the emu8086 emulator.
>
> **Important scope note:** Some later sections compare 8086 with 32-bit and 64-bit x86. Those modes share many concepts, but they are not interchangeable. Syntax also depends on the assembler (emu8086, MASM, NASM, etc.).

## Table of Contents

- [Execution Basics](#execution-basics)
- [General-Purpose Registers](#general-purpose-registers)
- [Segment and Special Registers](#segment-and-special-registers)
- [Printing Characters](#printing-characters)
- [Memory Addressing](#memory-addressing)
- [The Stack](#the-stack)
- [Interrupts](#interrupts)
- [I/O Operations](#io-operations)
- [Arithmetic Instructions](#arithmetic-instructions)
- [CPU Flags and Conditional Jumps](#cpu-flags-and-conditional-jumps)
- [Near and Far Jumps and Calls](#near-and-far-jumps-and-calls)
- [String Instructions: LODSB and STOSB](#string-instructions-lodsb-and-stosb)
- [Local Variables and Stack Frames](#local-variables-and-stack-frames)
- [8086, 32-bit, and 64-bit x86](#8086-32-bit-and-64-bit-x86)

---

## Execution Basics

In normal sequential execution, the CPU fetches and executes instructions in order, from one instruction to the next.

Control-flow instructions—such as `JMP`, conditional jumps, `CALL`, `RET`, and interrupts—can change that order.

```assembly
mov ax, 10
mov bx, 20
add ax, bx
```

The CPU executes these instructions in sequence unless an instruction changes the flow.

## General-Purpose Registers

Registers are small, very fast storage locations inside the CPU. Assembly instructions use them to hold values, addresses, counters, and intermediate results.

The original 8086 has four general-purpose 16-bit registers: `AX`, `BX`, `CX`, and `DX`. Each can be accessed as two separate 8-bit registers.

```text
AX = AH:AL
BX = BH:BL
CX = CH:CL
DX = DH:DL
```

- `AH`, `BH`, `CH`, and `DH` are the high bytes.
- `AL`, `BL`, `CL`, and `DL` are the low bytes.

For example:

```assembly
mov ax, 0FFFFh    ; AX = FFFFh, AH = FFh, AL = FFh
mov al, 30h       ; Change only AL; AX becomes FF30h
```

The value `30h` is hexadecimal. In emu8086 examples, the `h` suffix is commonly used for hexadecimal values.

### Common uses

| Register | Common use |
|---|---|
| `AX` | Accumulator; commonly used by arithmetic and I/O-related routines |
| `BX` | Base register; can participate in memory addressing |
| `CX` | Counter; commonly used by loop instructions |
| `DX` | Data register; used with some multiplication, division, and I/O instructions |

These are common conventions, not strict rules for every instruction.

## Segment and Special Registers

The 8086 uses segment registers and offset registers to address memory.

### Segment registers

| Register | Name | Purpose |
|---|---|---|
| `CS` | Code Segment | Segment used to fetch instructions |
| `DS` | Data Segment | Default segment for most data accesses |
| `SS` | Stack Segment | Segment used for stack operations |
| `ES` | Extra Segment | Additional segment, especially useful with string instructions |

### Other important registers

| Register | Name | Purpose |
|---|---|---|
| `IP` | Instruction Pointer | Offset of the next instruction to execute |
| `SP` | Stack Pointer | Offset of the current top of the stack |
| `BP` | Base Pointer | Often used to access function parameters and local variables |
| `SI` | Source Index | Source offset used by string instructions and some memory operands |
| `DI` | Destination Index | Destination offset used by string instructions and some memory operands |
| `FLAGS` | Flags Register | Stores status and control flags |

**Important:** `BP`, `SI`, and `DI` are not segment registers. They are 16-bit registers that can also be used for general calculations and addressing.

The pair `CS:IP` identifies the next instruction. The pair `SS:SP` identifies the current stack position.

> In 32-bit x86, many corresponding registers have extended names, such as `EAX`, `ESP`, and `EIP`. In 64-bit x86, they include names such as `RAX`, `RSP`, and `RIP`.

## Printing Characters

In a BIOS-based 16-bit real-mode environment, interrupt `10h` provides video services. Function `0Eh` is the teletype output function.

```assembly
mov ah, 0Eh       ; BIOS teletype output function
mov al, 'A'       ; Character to display
int 10h            ; Call BIOS video service
```

This is a BIOS service, not a general-purpose operating-system system call. It is suitable for real-mode examples such as bootloader experiments.

## Simple Hello World

This example uses a zero-terminated string. `LODSB` reads one byte from `DS:SI` into `AL` and advances `SI` when the Direction Flag is clear.

```assembly
org 100h

jmp main

message db 'Hello World!', 0

print_string:
    cld                 ; Make string instructions move forward
    mov ah, 0Eh

print_loop:
    lodsb               ; AL = [DS:SI], then SI increases by 1
    cmp al, 0
    je print_done
    int 10h
    jmp print_loop

print_done:
    ret

main:
    mov si, message
    call print_string

    ; Terminate a DOS .COM program
    mov ax, 4C00h
    int 21h
```

`ORG 100h` is commonly used for DOS `.COM` programs because they begin at offset `0100h` in their program segment. The termination code above assumes a DOS-compatible environment; an emulator may provide its own program-exit behavior.

## Memory Addressing

Square brackets ( [Address] ) indicate a memory access. The expression inside the brackets identifies the memory offset or effective address.

For example:

```assembly
mov al, [bx]       ; Read one byte from memory at DS:BX
mov [bx], al       ; Write AL to memory at DS:BX
```

On the 8086, not every register can be used in every memory-address expression. The 8086 addressing forms use combinations of `BX`, `BP`, `SI`, and `DI` (plus optional displacements). You cannot use `[AX]` as a normal 8086 effective address.

### Specifying the data size

When the assembler cannot determine the memory operand size, specify it explicitly.

```assembly
mov byte ptr [bx], 0FFh    ; Write one byte
mov word ptr [bx], 0FFFFh  ; Write one word (two bytes)
```

The exact spelling of size qualifiers depends on the assembler. MASM-style syntax commonly uses `BYTE PTR` and `WORD PTR`.

### Reading from memory

```assembly
mov ax, [0000h]    ; Read a 16-bit word from DS:0000h
```

The 8086 is little-endian. For a word stored at consecutive addresses, the least significant byte is at the lower address.

For example, if memory contains:

```text
Address     Byte
1000h       34h
1001h       12h
```

Then:

```assembly
mov ax, [1000h]    ; AX = 1234h
```

### Real-mode address calculation

In 8086 real mode, a segment:offset pair is translated into a physical address using:

```text
Physical address = (Segment × 16) + Offset
```

For example:

```text
DS = 0300h
Offset = 00FFh

Physical address = (0300h × 10h) + 00FFh
                 = 3000h + 00FFh
                 = 30FFh
```

A segment register does not hold a complete physical address. It holds a segment value, which is shifted left by four bits when forming the real-mode address.

### Loading a segment register

You cannot load an immediate value directly into a segment register with an instruction such as `MOV DS, 0300h`.

Instead, move the value through a general-purpose register:

```assembly
mov ax, 0300h
mov ds, ax

mov byte ptr [00FFh], 30h
```

This writes byte `30h` to the memory location addressed by `DS:00FFh`.

### Far addresses

A far address contains both a segment and an offset.

```assembly
jmp 07C0h:00FFh
```

Conceptually, this loads:

```text
CS = 07C0h
IP = 00FFh
```

The corresponding real-mode physical address is:

```text
(07C0h × 10h) + 00FFh = 7CFFh
```

Different segment:offset pairs can refer to the same physical address.

---

## The Stack

The stack is a memory area used for temporary data, return addresses, saved registers, and function-related information.

It follows the **Last In, First Out (LIFO)** principle: the last value pushed is the first value popped.

### Stack-related registers

```text
SS = Stack Segment
SP = Stack Pointer
BP = Base Pointer
```

In 8086 real mode, the physical address represented by `SS:SP` is:

```text
Physical address = (SS × 16) + SP
```

### PUSH and POP

On the 8086, `PUSH` and `POP` operate on 16-bit words.

- `PUSH` decreases `SP` by 2, then stores a word at `SS:SP`.
- `POP` reads a word from `SS:SP`, then increases `SP` by 2.

Example:

```assembly
mov ax, 0FFFFh
push ax

mov ax, 01234h
push ax

pop bx             ; BX = 1234h
pop ax             ; AX = FFFFh
```

The last value pushed (`1234h`) is the first value popped.

> The original 8086 does not support `PUSH immediate`. Load the value into a register first, then push the register. Immediate `PUSH` support was added in later x86 processors.

### Little-endian storage

A word such as `1234h` is stored in memory as:

```text
Lower address  -> 34h
Next address   -> 12h
```

For example, if `SP` becomes `FFF4h` after a push, the two bytes of the pushed word are stored at `SS:FFF4h` and `SS:FFF5h`.

### Stack and heap

A process may use memory for different purposes, including a stack and a heap. Their exact layout and growth directions depend on the operating system, executable format, and runtime environment.

| Area | Typical purpose |
|---|---|
| Stack | Function-call state, return addresses, saved registers, and local variables |
| Heap | Dynamically allocated memory |

The CPU updates the stack pointer for stack instructions and calls/returns. Programs and calling conventions determine how stack space is used. Heap allocation is normally managed by a program, runtime allocator, or operating system—not automatically by the CPU.

---

## Interrupts

An interrupt transfers control to a handler through an interrupt vector.

In 8086 real mode, the Interrupt Vector Table (IVT) is located at physical address `00000h`. It contains 256 entries, each four bytes long:

```text
Vector n starts at physical address n × 4

Bytes 0–1: handler offset (IP)
Bytes 2–3: handler segment (CS)
```

For example, `INT 10h` invokes interrupt vector `10h`, commonly used for BIOS video services.

### What happens when INT executes?

At a high level, the processor:

1. Pushes the FLAGS register onto the stack.
2. Clears the Interrupt Flag (IF) and Trap Flag (TF).
3. Pushes the current CS and return IP onto the stack.
4. Loads the handler's IP and CS from the interrupt vector.
5. Begins executing the interrupt handler.

The `IRET` instruction returns from an interrupt by restoring IP, CS, and FLAGS from the stack.

### Reading an interrupt vector

Each IVT entry occupies four bytes. For vector `10h`, the entry starts at physical address `10h × 4 = 40h`.

### Installing a custom interrupt handler

The following is a conceptual 8086 real-mode example that installs a handler at vector `60h`. It assumes the code is executing in a suitable environment and that the handler's segment and offset are valid.

```assembly
push ds

xor ax, ax
mov ds, ax                 ; DS = 0000h, so DS:offset addresses the IVT

mov word ptr [0180h], offset my_handler
mov ax, cs
mov word ptr [0182h], ax   ; Vector 60h is at 60h × 4 = 0180h

pop ds

int 60h

; ...rest of program...

my_handler:
    ; Handler work goes here
    iret
```

**Important cautions:**

- This overwrites the existing vector. A real program should save the old vector and restore it before exiting.
- Do not casually replace vector `00h`: it is the divide-error exception vector.
- An interrupt handler must preserve any registers it changes if the calling environment expects them to be preserved.
- Use `IRET`, not `RET`, to return from an interrupt handler.
- Interrupt-vector installation is environment-sensitive; DOS provides services for managing vectors.

---

## I/O Operations

The `IN` and `OUT` instructions communicate with hardware through I/O port addresses.

Examples:

```assembly
in al, 60h          ; Read one byte from I/O port 60h
```

```assembly
mov al, 13h
out 80h, al         ; Write AL to I/O port 80h
```

These are examples of port I/O instructions. The port number and the meaning of the data depend on the hardware.

**Important:** Writing to an I/O port is not the same as writing to a memory address or directly writing a disk sector. Disk access requires the appropriate controller interface, commands, and device-specific handling.

---

## Arithmetic Instructions

| Instruction | Operation | Description |
|---|---|---|
| `ADD` | Addition | Adds the source operand to the destination |
| `SUB` | Subtraction | Subtracts the source operand from the destination |
| `MUL` | Unsigned multiplication | Multiplies unsigned values |
| `IMUL` | Signed multiplication | Multiplies signed values |
| `DIV` | Unsigned division | Divides unsigned values |
| `IDIV` | Signed division | Divides signed values |

### MUL result locations

The destination registers depend on the operand size:

| Operand size | Implicit operation | Result |
|---|---|---|
| 8-bit | `AL × operand` | `AX` |
| 16-bit | `AX × operand` | `DX:AX` |

Example: 8-bit multiplication

```assembly
mov al, 20
mov bl, 12
mul bl              ; AX = AL × BL = 240 (00F0h)
```

Example: 16-bit multiplication

```assembly
mov ax, 2000
mov bx, 20
mul bx              ; DX:AX = AX × BX
```

The full 32-bit result is stored in `DX:AX`. `DX` may be zero if the result fits in 16 bits.

### DIV result locations

| Divisor size | Dividend | Quotient | Remainder |
|---|---|---|---|
| 8-bit | `AX` | `AL` | `AH` |
| 16-bit | `DX:AX` | `AX` | `DX` |

Example: 8-bit division

```assembly
mov ax, 20
mov bl, 10
div bl              ; AL = 2, AH = 0
```

Example: 16-bit division

```assembly
xor dx, dx
mov ax, 20
mov bx, 10
div bx              ; AX = 2, DX = 0
```

**Important:** The divisor must not be zero, and the quotient must fit in its destination. Otherwise, the processor raises a divide-error exception. The status flags are undefined after `DIV` and `IDIV`; do not rely on them to test the result.

---

## CPU Flags and Conditional Jumps

The FLAGS register contains individual status and control bits. Arithmetic, logical, and other instructions update some of these flags.

### Common 8086 flags

| Flag | Name | Meaning |
|---|---|---|
| `CF` | Carry Flag | Indicates an unsigned carry or borrow |
| `ZF` | Zero Flag | Set when the result is zero |
| `SF` | Sign Flag | Copies the most significant bit of the result |
| `OF` | Overflow Flag | Indicates signed arithmetic overflow |
| `AF` | Auxiliary Carry | Indicates carry/borrow between the low and high nibbles |
| `PF` | Parity Flag | Set when the low byte of the result has even parity |
| `IF` | Interrupt Flag | Controls recognition of maskable hardware interrupts |
| `DF` | Direction Flag | Controls the direction of string operations |
| `TF` | Trap Flag | Enables single-step operation |

Examples of instructions that affect flags:

```assembly
add ax, bx          ; Updates arithmetic flags
sub cx, dx          ; Updates arithmetic flags
cmp ax, bx          ; Performs a subtraction for flags only
```

`CMP` does not save the subtraction result. It updates flags as if it had performed `destination - source`.

### Conditional jumps

Conditional jumps inspect flags and decide whether to branch.

```assembly
cmp ax, bx
je equal_label      ; Jump if ZF = 1
jne not_equal       ; Jump if ZF = 0
jc carry_label      ; Jump if CF = 1
```

### Common conditional jumps

| Instruction | Condition | Meaning |
|---|---|---|
| `JE` / `JZ` | `ZF = 1` | Equal / zero |
| `JNE` / `JNZ` | `ZF = 0` | Not equal / not zero |
| `JC` / `JB` / `JNAE` | `CF = 1` | Carry / below (unsigned) |
| `JNC` / `JAE` / `JNB` | `CF = 0` | No carry / above or equal (unsigned) |
| `JA` / `JNBE` | `CF = 0` and `ZF = 0` | Above (unsigned) |
| `JBE` / `JNA` | `CF = 1` or `ZF = 1` | Below or equal (unsigned) |
| `JG` / `JNLE` | `ZF = 0` and `SF = OF` | Greater (signed) |
| `JGE` / `JNL` | `SF = OF` | Greater or equal (signed) |
| `JL` / `JNGE` | `SF ≠ OF` | Less (signed) |
| `JLE` / `JNG` | `ZF = 1` or `SF ≠ OF` | Less or equal (signed) |
| `JO` | `OF = 1` | Overflow |
| `JNO` | `OF = 0` | No overflow |
| `JS` | `SF = 1` | Sign |
| `JNS` | `SF = 0` | No sign |

**Signed vs. unsigned comparisons matter.** Use `JA`/`JB` for unsigned values and `JG`/`JL` for signed values.

`JMP` is an unconditional jump; it does not depend on flags.

---

## Near and Far Jumps and Calls

A jump changes the flow of execution. In 16-bit x86, near and far describe how the destination address is represented.

### Near jump

```assembly
jmp next_instruction
```

A near jump changes `IP` but keeps `CS` unchanged. The destination is within the current code segment.

```assembly
start:
    mov ax, 10
    jmp next

    mov bx, 20       ; This instruction is skipped

next:
    mov cx, 30
```

### Far jump

A far jump changes both `CS` and `IP`.

```assembly
jmp 1000h:0020h
```

Conceptually, this loads:

```text
CS = 1000h
IP = 0020h
```

Far jumps are used when execution must transfer to a different code segment. A far jump does not, by itself, switch the processor into another mode.

### Near jump vs. far jump

| Feature | Near jump | Far jump |
|---|---|---|
| Changes `IP` | Yes | Yes |
| Changes `CS` | No | Yes |
| Destination | Current code segment | Another segment:offset |

### Segment:offset addressing

In real mode:

```text
Physical address = (Segment × 16) + Offset
```

Example:

```text
CS = 1000h
IP = 0020h

Physical address = (1000h × 10h) + 0020h
                 = 10020h
```

### Segment registers across x86 generations

| Register | Present in original 8086? | Purpose |
|---|---:|---|
| `CS` | Yes | Code segment |
| `DS` | Yes | Data segment |
| `ES` | Yes | Extra segment |
| `SS` | Yes | Stack segment |
| `FS` | No | Additional segment register, introduced with 80386 |
| `GS` | No | Additional segment register, introduced with 80386 |

The meaning of segment registers depends on the processor mode. In protected mode, segment registers select descriptors; in 64-bit mode, most traditional segment bases are not used for ordinary addressing.

### Near call and far call

A `CALL` saves a return address on the stack and transfers execution to a procedure.

Near call:

```assembly
call my_function
```

A near call saves the return `IP` and keeps `CS` unchanged. It returns with `RET`.

Far call:

```assembly
; The exact syntax for a far call depends on the assembler.
call far ptr far_function
```

A far call saves the return `CS:IP` and transfers to another code segment. It returns with `RETF` (also called `RETF`/far return in assembler documentation).

| Feature | Near call | Far call |
|---|---|---|
| Saves return `IP` | Yes | Yes |
| Saves return `CS` | No | Yes |
| Changes `CS` | No | Yes |
| Return instruction | `RET` | `RETF` |

### Quick reference

```text
NEAR JUMP:
    Changes IP
    Keeps CS unchanged

FAR JUMP:
    Changes CS and IP

NEAR CALL:
    Saves return IP
    Keeps CS unchanged

FAR CALL:
    Saves return CS:IP
    Changes CS and IP
```

**Key concept:** Near and far describe how a control-transfer instruction handles code-segment boundaries. They do not simply mean “short distance” and “long distance” in physical memory.

---

## String Instructions: LODSB and STOSB

String instructions process data at memory locations addressed by index registers. Their direction is controlled by the Direction Flag (`DF`).

- If `DF = 0`, the index register increases after each operation.
- If `DF = 1`, the index register decreases after each operation.

Use `CLD` to clear DF (forward direction) and `STD` to set DF (backward direction).

### LODSB — Load String Byte

`LODSB` reads one byte from `DS:SI` into `AL`.

```text
AL = [DS:SI]

If DF = 0:
    SI = SI + 1
If DF = 1:
    SI = SI - 1
```

Related forms:

| Instruction | Operation in 16-bit mode |
|---|---|
| `LODSB` | Load byte from `DS:SI` into `AL` |
| `LODSW` | Load word from `DS:SI` into `AX` |

In later 32-bit and 64-bit modes, the corresponding source index registers are `ESI` and `RSI`, and the accumulator registers are `EAX` and `RAX` for wider forms.

### Example: read a zero-terminated string

```assembly
org 100h

jmp main

message db 'Hello', 0

main:
    mov si, message
    cld

read_loop:
    lodsb               ; AL = [DS:SI], SI advances
    cmp al, 0
    je finished

    ; AL contains the current character here.
    jmp read_loop

finished:
    mov ax, 4C00h
    int 21h
```

### STOSB — Store String Byte

`STOSB` writes the byte in `AL` to `ES:DI`.

```text
[ES:DI] = AL

If DF = 0:
    DI = DI + 1
If DF = 1:
    DI = DI - 1
```

Related form:

| Instruction | Operation in 16-bit mode |
|---|---|
| `STOSB` | Store `AL` at `ES:DI` |
| `STOSW` | Store `AX` at `ES:DI` |

Example:

```assembly
mov ax, 0B800h
mov es, ax             ; Example destination segment (text video memory)
mov di, 0
mov al, 'A'
cld
stosb                  ; Write AL to ES:DI, then increase DI
```

`LODSB` reads from the source addressed by `DS:SI`; `STOSB` writes to the destination addressed by `ES:DI`.

---

## Local Variables and Stack Frames

Compilers commonly use the stack to store local variables, saved registers, and function-call information. The exact layout depends on the calling convention and compiler.

### 32-bit x86 example

This is a typical frame-pointer-based function prologue:

```assembly
push ebp
mov ebp, esp
sub esp, 8              ; Reserve 8 bytes for local variables

mov dword [ebp-4], 30   ; First 32-bit local variable
mov dword [ebp-8], 80   ; Second 32-bit local variable

; Function body goes here

mov esp, ebp            ; Release local-variable space
pop ebp                 ; Restore previous frame pointer
ret
```

Notes:

- `EBP` is used as a stable reference point for the stack frame.
- `ESP` points to the current top of the stack.
- `SUB ESP, 8` reserves 8 bytes, not 8 bits.
- `DWORD` means 4 bytes (32 bits).
- The syntax shown is NASM-style for memory-size qualifiers.

### 8086 example: add two local variables

The 8086 uses 16-bit registers, so each word occupies 2 bytes.

```assembly
push bp
mov bp, sp
sub sp, 4               ; Reserve 4 bytes for two 16-bit variables

mov word ptr [bp-2], 35h
mov word ptr [bp-4], 35h

mov ax, [bp-4]
add ax, [bp-2]          ; AX = 006Ah

mov sp, bp              ; Release local-variable space
pop bp
ret
```

In 8086 addressing, a memory operand based on `BP` uses `SS` by default, which is appropriate for stack variables.

**Important:** Reserve stack space before using `[BP-negative displacement]` for local variables. Otherwise, the memory has not been allocated as part of the current stack frame.

---

## 8086, 32-bit, and 64-bit x86

The 8086 is a 16-bit processor. Later x86 processors extended the architecture while retaining many instruction concepts.

| 16-bit (8086) | 32-bit x86 | 64-bit x86 |
|---|---|---|
| `AX` | `EAX` | `RAX` |
| `BX` | `EBX` | `RBX` |
| `CX` | `ECX` | `RCX` |
| `DX` | `EDX` | `RDX` |
| `SP` | `ESP` | `RSP` |
| `BP` | `EBP` | `RBP` |
| `SI` | `ESI` | `RSI` |
| `DI` | `EDI` | `RDI` |
| `IP` | `EIP` | `RIP` |

The `E` in names such as `EAX` means “extended.” The `R` prefix identifies the 64-bit register form.

Learning 8086 is useful for understanding registers, memory addressing, flags, the stack, and control flow. However, learning 8086 does **not** mean you have automatically learned all of 32-bit and 64-bit programming. Those modes introduce additional registers, addressing rules, calling conventions, operating-system interfaces, and other differences.

---

## Final Notes

- These notes focus on **8086 real mode** unless a section explicitly says otherwise.
- Check the syntax supported by your assembler. emu8086, MASM, and NASM do not accept exactly the same syntax.
- Be careful when mixing 16-bit, 32-bit, and 64-bit examples.
- When debugging, check register values, memory contents, segment values, and FLAGS—not only the instruction text.

Good luck :)

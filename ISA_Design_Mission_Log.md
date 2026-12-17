 ISA Design Project Mission Log

**Student Name:** Kaitlyn Olcay
**GitHub Username:** K8-Olcay
**Repository:** https://github.com/K8-Olcay/M12-ISA-Design.git
**Semester:** Fall 2026

---

## How to Use This Log

This is a paper-and-pencil design project. You will design a small
instruction set architecture (ISA) over eight missions, each based on one
section of the Nandsmith guide:

https://nandsmith.com/learn/design-your-own-instruction-set

You do **not** need to build hardware or write a simulator. You will make
design decisions, document them, revise them when later missions force you
to, and prove the result works by hand-assembling and hand-executing a
program in your own ISA.

Complete one mission at a time, in order. Later missions depend on earlier
decisions.

**Format:** Tables, diagrams, and short prose answers. Hand-drawn diagrams
are fine if photographed or embedded clearly.

**Honesty requirement:** If a later mission forces you to change an earlier
decision, that is not a mistake, that is the project working. Document the
revision and explain what forced it.

**Reminder:** Commit and push this file to GitHub after every mission.

---

## Grading Criteria

| Criterion | Weight |
|-----------|--------|
| All eight missions complete with required tables/diagrams | 30% |
| Internal consistency (spec, opcodes, and programs agree) | 25% |
| Justified trade-offs using the guide's vocabulary | 25% |
| Hand-assembly and hand-execution correctness | 10% |
| Final reflection quality | 10% |

---

## Design Brief

Your machine is the **M-12**. Unless your instructor assigns you a
variation, it must satisfy these fixed constraints:

- Fixed **12-bit instruction word**
- Fixed **12-bit data word** (two's complement signed integers)
- Between **4 and 8 general-purpose registers**
- At least **256 words of addressable memory**
- Must be able to execute these four target programs:
  1. `max(a, b)` — larger of two values
  2. `sum_array` — sum of 8 consecutive values in memory
  3. `countdown` — a loop from 7 down to 0
  4. `abs_value` — absolute value of a signed number

These four programs are the test suite for every decision you make. If a
choice makes one of them impossible or absurd, it is the wrong choice.

---

## Resources

| Resource | Link | Used in |
|---|---|---|
| Nandsmith ISA guide | https://nandsmith.com/learn/design-your-own-instruction-set | All missions |
| Nandsmith — MARIE museum | https://nandsmith.com/computers/marie | Optional reference |
| Nandsmith — LC-3 museum | https://nandsmith.com/computers/lc-3 | Optional reference |
| Your course notes on ISA, two's complement, assembly | [link or "in class"] | Missions 01, 03, 06 |

---

## Mission 01 · The Contract

**Date completed:** 12/15/2026

### Read First

The opening section of the Nandsmith guide: "What an ISA is (and isn't)."

### Big Idea

An ISA is a promise: "if you put these bits in memory, the machine will do
this." It says nothing about how the machine is built.

### Deliverables

1. Restate the M-12 design brief in your own words. List every fixed
   constraint.

The M-12 is a small instruction set architecture (ISA) designed to execute basic programs using a fixed set of instructions. Each instruction must be 12 bits long, and data must be stored as 12 bit signed integers using two's complement. The machine must have between 4 and 8 general purpose registers and support at least 256 addressable memory words.

The ISA must support four programs:

- **max(a, b):** Determine the larger of two numbers.
- **sum_array:** Add eight consecutive values stored in memory.
- **countdown:** Count backward from 7 to 0.
- **abs_value:** Calculate the absolute value of a signed number.

The goal is to design an instruction set that satisfies these requirements while making efficient use of the available 12 bits.

2. In one paragraph, explain the difference between an **ISA** and an
   **implementation**. Give one example of two machines with the same ISA
   but different implementations.

 An ISA defines the instructions a computer can execute, how they are represented in binary, and how they interact with registers and memory. An implementation is the physical hardware design that carries out those instructions. Different processors can use the same ISA while having different internal designs. For example, the Intel 8086 and modern Intel x86 processors share a compatible instruction set architecture, even though their hardware implementations are different.

3. For each target program below, list what the ISA must be able to do:

| Target program | Required capabilities |
|---|---|
| max(a, b) | Compare two values, use conditional branching, and select the larger value. |
| sum_array | Access consecutive memory locations, load values, perform addition, and repeat operations using a loop. |
| countdown | Initialize a counter, subtract values, check a condition, and branch to repeat until completion. |
| abs_value | Identify negative values, use conditional branching, and negate a value when necessary. |

### Experiment (Constraint Change)

**What changed:** The M-12 instruction word shrinks from 12 bits to 8 bits.

**What I expected:**
[What did you think would happen to your design?]
Reducing the instruction size from 12 bits to 8 bits would limit how much information each instruction could contain, making some operations more difficult.

**What actually happened:**
[Which target programs became harder? Which capabilities no longer fit?]
With only 8 bits, fewer bits are available for opcodes, registers, and immediate values. This makes programs like `sum_array` harder because accessing memory addresses may require additional instructions. Programs such as `max(a, b)` and `abs_value` could also require more instructions for comparisons and conditional operations.

**What I changed / interpretation:**
[What does this tell you about why real machines choose their word size?]
This experiment shows that instruction size affects how much information can fit into a single instruction. Larger instruction words provide more room for operations and operands, while smaller words require simpler instructions or additional steps.

### Comprehension Questions

1. Why does the ISA deliberately leave out how the hardware works?

An ISA focuses on what instructions a computer can execute rather than how the hardware performs them. This allows different processors to use the same instruction set even if their internal hardware designs are different.

2. Can two different instruction sets run on the same physical machine? Explain.

Yes, a physical machine can support multiple instruction sets if its hardware is designed to execute them or if software translates the instructions. This allows one computer to run programs written for different architectures.

3. What is the most demanding capability in the four target programs, and why?

The most demanding capability is accessing memory while using a loop, especially for `sum_array`. The ISA must retrieve eight consecutive values, add them together, and track its progress. This requires memory access, arithmetic operations, and control flow to work together.

---

## Mission 02 · Choose Your Operand Style

**Date completed:** 12/15/2026

### Read First

Nandsmith guide, "Decision 1: how many operands?"

### Big Idea

How many things one instruction can name changes instruction count,
instruction size, and hardware complexity all at once.

### Deliverables

1. Choose one operand style for the M-12:

   - Stack (0 operands)
   - Accumulator (1 operand)
   - Two-address (2 operands)
   - Three-address load/store (3 operands)

I chose the two address operand style for the M-12. This style allows instructions to use two operands while storing the result in one of them. It provides a balance between instruction size and functionality, making it a practical choice for the M-12's 12 bit instruction limit.

2. Show `c = a + b` written in your chosen style.

Using the two-address operand style with register-indirect memory access:

    LI $t0, 20
    LOAD $s0, [$t0]
    ADDI $t0, 1
    LOAD $s1, [$t0]
    ADD $s0, $s1
    ADDI $t0, 1
    STORE $s0, [$t0]

3. Write the `max(a, b)` target program as a sequence of instructions in
   your chosen style. Pseudocode is fine, but use your style faithfully.

LI $t0, 20
LOAD $s0, [$t0]
ADDI $t0, 1
LOAD $s1, [$t0]

CMP $s0, $s1
BR.GE done
MOV $s0, $s1

done:
ADDI $t0, 1
STORE $s0, [$t0]

4. Fill in this table:

| Operand style I chose | Why |
|---|---|
| Two address | I chose the two address style because it uses fewer register fields than a three address design, leaving more room within the 12 bit instruction limit. It supports arithmetic and comparisons needed for the target programs while allowing separate LOAD and STORE instructions for memory access. |

### Experiment (Constraint Change)

**What changed:** You must now use the **opposite** style (if you chose
two-address, use three-address; if you chose accumulator, use stack).

**What I expected:**
[What did you think would get better or worse?]
Switching from two address to three address instructions would make calculations more flexible because the result could be stored in a separate register without overwriting either original value. I expected the additional register field to make instructions harder to fit within the M-12's 12 bit limit.

**What actually happened:**
[Rewrite `max(a, b)` in the new style and compare instruction counts.]
    LOAD $s0, a
    LOAD $s1, b
    BGE $s0, $s1, done
    ADD $s0, $s1, $zero

done:
    STORE result, $s0

The updated two address version uses 9 instructions, while the experimental three-address version uses 5 instructions. The difference is partly due to the memory addressing approach and the combined comparison and branch instruction, not just the operand style. Three address instructions offer more flexibility but require additional bits to identify registers.

**My interpretation:**
[Which style would win if the instruction word were only 8 bits? Why?]
If the instruction word were only 8 bits, the two address style would be more practical because it requires fewer register fields. Three address instructions provide more flexibility, but identifying three registers leaves less room for opcodes and other information. The two address style offers a better balance for a machine with limited instruction space.

### Comprehension Questions

1. Why do fewer operands mean shorter instructions but more instructions
   per program?
   Fewer operands require fewer bits to identify registers or memory locations, allowing instructions to be shorter. However, more instructions may be needed to complete a task because values must sometimes be loaded, moved, or stored separately.

2. Why do three-address machines usually separate `load/store` from
   arithmetic?
   Three address machines typically separate load/store operations from arithmetic so calculations can be performed using registers. This simplifies instruction design and allows arithmetic instructions to use a consistent format, similar to the MIPS architecture.

3. Which operand style would make `sum_array` most painful, and why?
   The stack based operand style would make `sum_array` more difficult because each value must be pushed onto the stack before performing calculations. This requires more instructions to manage the data, making the program longer and less direct than using registers. 

---

## Mission 03 · The Encoding Budget

**Date completed:** 12/15/2026

### Read First

Nandsmith guide, "Decision 2: the encoding."

### Big Idea

The instruction word is a fixed budget. Opcode bits, register bits, and
immediate/address bits all compete for the same 12 positions.

### Deliverables

1. Draw every instruction format your ISA needs. Use a diagram like this
   and fill in real bit ranges:
11 10  9  8  7  6  5  4  3  2  1  0
**R-Type (Register Instructions)**

    Bits:    11–8     7–6    5–4     3–0
            +-------+------+------+------+
            | Opcode|  rd  |  rs  | 0000 |
            +-------+------+------+------+
                4      2      2      4

**I-Type (Immediate Instructions)**

    Bits:    11–8     7–6       5–0
            +-------+------+-----------+
            | Opcode|  rd  | Immediate |
            +-------+------+-----------+
                4      2         6

**M-Type (Memory Instructions)**

    Bits:    11–8     7–6    5–4     3–0
            +-------+------+------+------+
            | Opcode|  rd  |  ra  | 0000 |
            +-------+------+------+------+
                4      2      2      4

**B-Type (Branch Instructions)**

    Bits:    11–8     7–6       5–0
            +-------+------+-----------+
            | Opcode| Cond |  Offset   |
            +-------+------+-----------+
                4      2         6


2. Fill in your opcode table. Add rows for every operation in your ISA:

| Mnemonic | Operation | Format | Opcode (binary) | Notes |
|---|---|---|---|---|
| ADD | Add two registers | R-Type | 0000 | Result stored in rd |
| SUB | Subtract two registers | R-Type | 0001 | Result stored in rd |
| MOV | Copy register value | R-Type | 0010 | Copies rs into rd |
| CMP | Compare two registers | R-Type | 0011 | Sets comparison flags |
| LOAD | Load value from memory | M-Type | 0100 | Address stored in ra |
| STORE | Store value in memory | M-Type | 0101 | Address stored in ra |
| LI | Load immediate value | I-Type | 0110 | Unsigned immediate: 0 to 63 |
| ADDI | Add immediate value | I-Type | 0111 | Signed immediate: -32 to 31 |
| BR | Branch based on condition | B-Type | 1000 | Uses flags and signed PC-relative offset |
| ANDI | Bitwise AND with immediate | I-Type | 1001 | Unsigned immediate: 0 to 63 |
| SRL | Shift right logical | I-Type | 1010 | Shift amount: 0 to 11 |

3. Answer:

a. What is the largest immediate value your format can encode?
    The I-Type format uses a 6 bit immediate field. For unsigned values, the maximum is 63 (2⁶ − 1). For signed two's complement values, the range is -32 to +31. The M-12 uses unsigned immediates for LI and signed immediates for ADDI.

b. How many operations could you support if you removed one register
   bit? Why did you choose the split you chose?
    Removing one register bit and assigning it to the opcode would increase the possible opcode patterns from 16 to 32. However, the reduced register field could identify only two registers instead of four. I chose the 4 bit opcode and 2 bit register fields to support four registers while keeping enough opcode patterns for the M-12's required operations.


c. Did Mission 02's operand decision have to change to fit 12 bits?
   What changed and why?
   No, I kept the two address operand style because it fits within the 12 bit instruction limit. I introduced multiple instruction formats to handle different operations. Register instructions use two register fields, while immediate instructions use one register field to allow more bits for constants. Memory instructions use register indirect addressing instead of storing full memory addresses in the instruction.

### Experiment (Constraint Change)

**What changed:** Your register field grows from 2 bits to 3 bits.

**What I expected:**
[What did you think would happen to your opcode or immediate budget?]
Increasing the register field from 2 bits to 3 bits would allow the M-12 to support eight registers instead of four. I expected this change to reduce the number of bits available for other instruction fields because the instruction size must remain 12 bits.

**What actually happened:**
[Show the new format and which instruction lost bits.]
Increasing both register fields from 2 bits to 3 bits required two additional bits. To keep the instruction length at 12 bits, the R Type format's reserved field decreased from 4 bits to 2 bits.

Original R Type:

    Bits:    11–8     7–6    5–4     3–0
            +-------+------+------+------+
            | Opcode|  rd  |  rs  | 0000 |
            +-------+------+------+------+
                4      2      2      4

Modified R Type:

    Bits:    11–8    7–5    4–2   1–0
            +-------+------+------+----+
            | Opcode|  rd  |  rs  | 00 |
            +-------+------+------+----+
                4      3      3     2

**My interpretation:**
[Why is encoding always a zero-sum trade-off?]
Instruction encoding is a zero sum trade off because the total instruction size is fixed. Increasing the bits available for registers, opcodes, or immediate values reduces the space available for other fields. This requires balancing instruction capabilities within the 12 bit limit.

### Comprehension Questions

1. Why do real ISAs use multiple instruction formats instead of one?
Real ISAs use multiple instruction formats because different operations require different information. Using separate formats allows instructions to allocate bits for registers, immediate values, or memory addressing while staying within the fixed instruction size.

2. What is the advantage of keeping fields in the same bit position in
every format?
Keeping fields in the same bit positions makes instruction decoding simpler because the processor knows where to find information such as register numbers. This reduces decoding complexity and allows different instruction formats to share a consistent structure.

3. Why would fixed-length instructions be easier to fetch and decode than
variable-length ones?
Fixed length instructions are easier to fetch and decode because every instruction has the same number of bits. This allows the processor to locate and interpret instructions consistently without first determining their length, simplifying instruction processing.

---

## Mission 04 · Registers

**Date completed:** 12/16/2026

### Read First

Nandsmith guide, "Decision 3: registers."

### Big Idea

Registers are the fastest storage and the cheapest to name but every
register bit is one less bit somewhere else.

### Deliverables

1. Fill in your register table:

| Number | Name | Purpose | Special behavior |
|---|---|---|---|
| 00 | $s0 | Stores values and calculation results | None |
| 01 | $s1 | Stores a second value | None |
| 10 | $t0 | Holds temporary values and memory addresses | None |
| 11 | $t1 | Holds temporary values and loop counters | None |

2. State how many registers you chose and justify the number against the
12-bit budget.
I chose four general purpose registers for the M-12. Each register requires only 2 bits to identify, allowing more space within the 12 bit instruction format for opcodes and other fields. Four registers provide enough flexibility for the required programs while keeping the instruction encoding simple.

3. Decide: do you have a hard-wired zero register? Explain why or why not.
The M-12 does not have a hard wired zero register. Since the machine has only four general purpose registers, I chose to keep all four available for calculations and temporary storage. Instructions such as LI can be used to load zero into a register when needed.

4. Identify every special-purpose register your machine needs (PC, flags,
stack pointer, link register, etc.) and explain what it does.
The M-12 uses the following special purpose registers:

- **Program Counter (PC):** Holds the memory address of the next instruction to execute. Branch instructions can change the PC to control program execution.
- **Status Flags:** Store the results of comparisons, allowing conditional branches to determine whether a condition is true.

The M-12 does not include a stack pointer or link register because the four required programs do not require subroutine calls.

**Arithmetic Overflow:**

The M-12 uses 12 bit signed integers ranging from -2048 to +2047. Arithmetic results are limited to 12 bits, with overflow wrapping around using two's complement representation. For example, the absolute value of -2048 cannot be represented as a positive 12 bit signed integer, so the result remains -2048.

### Experiment (Constraint Change)

**What changed:** Your register count drops to 4.

**What I expected:**
[What did you think would happen to the target programs?]
Since I originally chose four general purpose registers, reducing the register count to four would not change my design. But I expected that having only four registers could make programs requiring several temporary values more difficult.

**What actually happened:**
[Which program suffered most? What did you have to add or change?]
The M-12 already uses four registers, so no changes were necessary, but  `sum_array` would be the most challenging because it needs registers to track the memory address, running total, loop counter, and current value. All four registers would be needed, leaving little flexibility for additional temporary values.

**My interpretation:**
[Why do modern CPUs have 16 or 32 registers but not 128?]
Modern CPUs often use 16 or 32 architectural registers because having more registers reduces the need to access memory frequently. Increasing the register count also requires more bits to identify each register and adds hardware complexity. A balanced number of registers provides flexibility without making instruction encoding unnecessarily complicated.

### Comprehension Questions

1. Why does "move" become "add with zero" if you have a zero register?
A zero register always contains the value 0. Adding zero to another register copies its value into the destination register without changing the original value. This allows a processor to perform a move operation using addition instead of requiring a separate MOV instruction.

2. Why must the program counter be accessible to the control-flow
instructions?
The program counter must be accessible to control flow instructions because it determines which instruction executes next. Branch and jump instructions modify the PC to change the program's execution order, allowing loops and conditional decisions.

3. What is the cost of saving many registers during a subroutine call?
Saving many registers during a subroutine call requires additional instructions and memory to preserve their values. This increases execution time because the registers must be saved before the subroutine uses them and restored afterward.

---

## Mission 05 · Addressing Modes

**Date completed:** 12/16/2026

### Read First

Nandsmith guide, "Decision 4: addressing modes."

### Big Idea

An instruction has to say where its data lives. The choice of addressing
modes decides whether arrays are natural or nightmarish.

### Deliverables

1. Choose one or two addressing modes for the M-12 and fill in this table:

| Mode | Syntax example | Effective address calculation | Used for |
|---|---|---|---|
| Register-indirect | `LOAD $s0, [$t0]` | Memory address = value in `$t0` | Accessing values stored in memory |
| Immediate | `ADDI $t0, 1` | No memory address; constant is included in the instruction | Updating counters and memory addresses |
| PC-relative (control flow) | `BR.EQ done` | Target address = next PC + signed offset | Conditional branches and loops |

**Control-Flow Addressing:**

The M-12 also uses PC relative addressing for branch instructions. Branch targets are calculated using a signed offset from the next instruction's address. This supports loops and conditional branching without requiring full memory addresses.

2. Show how your ISA accesses element `i` of an array that starts at
address `base`. Write the relevant instructions for `sum_array`.
The M-12 uses register indirect addressing to access consecutive array elements. The base address is stored in $t0 and increased after each element.

    LI $s0, 0
    LI $t0, 20
    LI $t1, 0

loop:
    LI $s1, 8
    CMP $t1, $s1
    BR.GE done

    LOAD $s1, [$t0]
    ADD $s0, $s1
    ADDI $t0, 1
    ADDI $t1, 1
    BR.AL loop

done:

3. Justify why you did **not** choose the other modes from the guide.
I chose register indirect and immediate addressing because they provide the memory access and constant values needed for the M-12's target programs. Direct addressing would require more bits to represent memory addresses, indexed and base + offset addressing would add complexity to the instruction format. PC relative addressing is useful for relocatable code, but it is not necessary for the M-12's basic data access.

4. State the rule: what happens if your `sum_array` program must add 8
values? Is unrolling 8 copies acceptable, or does your ISA support a
loop over memory? Explain.
The M-12 supports a loop to add eight consecutive values in memory. Unrolling the program into eight repeated operations would work, but using a loop is more efficient in terms of code size. Register indirect addressing allows the memory address to increase after each value, while conditional branching controls when the loop ends.

### Experiment (Constraint Change)

**What changed:** Your only addressing mode becomes **direct** (the
address is fixed inside the instruction).

**What I expected:**
[What did you think would happen to `sum_array`?]
Using only direct addressing would make `sum_array` more difficult because each memory address would need to be specified directly in an instruction. I expected this to require more instructions and make looping through consecutive memory locations less flexible.

**What actually happened:**
[Try to write `sum_array` with only direct addressing. What breaks?]
Using only direct addressing, `sum_array` would need to access each memory location separately.
For example, the eight values could be located at addresses 20 through 27. This creates an encoding problem. Addressing 256 memory words requires 8 address bits. With a 4 bit opcode, all 12 instruction bits would be used, leaving no room to identify a destination register.
The current M-12 instruction formats cannot support this approach without modification. Register indirect addressing avoids this limitation by storing the memory address in a register.

**My interpretation:**
[Why do load/store ISAs avoid rich addressing modes, and what do they use
instead?]
Load/store ISAs typically use simpler addressing modes to keep instruction encoding and hardware less complex. Instead of supporting many addressing modes, they use registers and arithmetic instructions to calculate memory addresses before accessing data. This approach works well with the M-12's 12 bit instruction limit.

### Comprehension Questions

1. What is the difference between immediate and direct addressing?
Immediate addressing includes the actual value directly in the instruction, and direct addressing includes the memory address where the value is stored. Immediate addressing uses a constant without accessing memory, and direct addressing retrieves data from a specified memory location.

2. Why is register-indirect addressing useful for arrays?
Register indirect addressing is useful for arrays because a register holds the memory address of the current element. The address can be updated to access consecutive elements without specifying each memory location separately in the instructions.

3. Why is PC-relative addressing important for code that can be loaded
anywhere in memory?
PC relative addressing allows instructions to calculate target addresses using an offset from the program counter. This makes programs easier to relocate in memory because branch instructions can use relative distances instead of fixed memory addresses.

---

## Mission 06 · Control Flow

**Date completed:** 12/16/2026

### Read First

Nandsmith guide, "Decision 5: control flow."

### Big Idea

A machine that cannot decide is a calculator. Branches, loops, and calls
are what make it a computer.

### Deliverables

1. Choose your branch mechanism:

- Flags set by the ALU, then branch on a flag, or
- Compare two registers inside the branch instruction, or
- Something else (describe it precisely).

The M-12 uses ALU status flags for conditional branching. The CMP instruction compares two registers and updates the flags. The BR instruction then checks the selected condition to determine whether the program should branch. This approach keeps the branch instruction compact within the 12 bit instruction limit.

2. Fill in your control-flow instruction table:

| Mnemonic | Operation | Format | Opcode | Condition |
|---|---|---|---|---|
| BR.AL | Unconditional branch | B-Type | 1000 | 00 - Always |
| BR.EQ | Branch if equal | B-Type | 1000 | 01 - Equal |
| BR.LT | Branch if less than | B-Type | 1000 | 10 - Less than |
| BR.GE | Branch if greater than or equal | B-Type | 1000 | 11 - Greater than or equal |

3. Write the `countdown` target program in your ISA. Show the loop
structure, the decrement, and the exit condition.
The M-12 uses a loop with conditional branching to count from 7 down to 0.

    LI $t0, 7
    LI $t1, 0

loop:
    CMP $t0, $t1
    BR.EQ done
    ADDI $t0, -1
    BR.AL loop

done:

4. If your ISA supports calls, describe how the return address is saved.
If it does not, explain why the target programs don't require calls.
The M-12 does not support subroutine calls because the four required programs can be executed using arithmetic, memory access, loops, and conditional branching. A link register or stack for storing return addresses is not necessary for these programs. Excluding subroutine calls also keeps the instruction set simpler within the 12 bit limit.

### Experiment (Constraint Change)

**What changed:** Replace your branch mechanism with the other one (flags
become register-compare, or the reverse).

**What I expected:**
[What did you think would get better or worse?]
Switching from ALU flags to register comparison branching would make control flow more similar to MIPS. I expected fewer instructions because the comparison and branch could happen together. Identifying two registers and a branch target would require more bits within the 12 bit instruction limit.

**What actually happened:**
[Rewrite one branch from `countdown` in the new mechanism.]
The original flag based approach uses two instructions:

    CMP $t0, $t1
    BR.EQ done

Using register comparison branching, these become:

    BEQ $t0, $t1, done

The register comparison approach reduces the instruction count from two to one. But the branch must encode two registers and an offset, leaving less room for the branch distance.

**My interpretation:**
[Why did MIPS/RISC-V move away from ALU flags?]
MIPS and RISC V use register comparison branching to avoid relying on separate ALU status flags. This allows branch instructions to make decisions directly using register values, reducing dependencies between instructions and simplifying control flow.

### Comprehension Questions

1. Why does a loop require at least one backward branch?
A loop requires a backward branch to return to an earlier instruction and repeat a set of operations. Without a backward branch, the program would continue forward instead of repeating until the loop's exit condition is met.

2. What is the difference between a jump and a branch?
A jump transfers program execution to another instruction unconditionally. A conditional branch changes the execution path only when a specified condition is met.

3. Why is a link register or return-address stack necessary for calls?
A link register or return address stack stores the address where execution should continue after a subroutine finishes. Without saving this address, the processor would not know where to return after completing the call.

---

## Mission 07 · The Assembler

**Date completed:** 12/17/2026

### Read First

Nandsmith guide, "The assembler."

### Big Idea

Text labels and mnemonics are for humans. The assembler is the translator
that turns them into the bits your ISA promises to interpret.

### Deliverables

1. Define your assembly syntax rules:

| Element | Syntax rule | Example |
|---|---|---|
| Instructions | Uppercase mnemonic followed by operands separated by commas | ADD $s0, $s1 |
| Registers | Use $s0, $s1, $t0, or $t1 | $t0 |
| Immediates | Use decimal integers directly | ADDI $t0, -1 |
| Labels | Use a name followed by a colon | loop: |
| Comments | Begin comments with # | # Decrease counter |

2. Define any data directives your assembler supports (`.word`, `.byte`,
etc.) and what they place in memory.
The M-12 assembler supports the `.word` directive, which places 12 bit data values into consecutive memory locations.

Example:

    numbers: .word 1, 2, 3, 4, 5, 6, 7, 8

Each value occupies one 12-bit memory word. The label `numbers` identifies the starting address of the array.

3. Describe your assembler's **two-pass** algorithm:

- Pass 1: what does it record?
- Pass 2: what does it encode, and how are labels resolved?

**Pass 1:** The assembler reads the program and records the memory address of each label in a symbol table. It also determines the location of instructions and data.

**Pass 2:** The assembler translates instructions into their 12 bit machine code using the opcode table. It replaces labels with their corresponding addresses or PC relative offsets and checks for invalid instructions or values that do not fit the instruction format.

4. Write a small assembly program containing a **forward reference** (a
branch to a label defined later) and show the label resolution step.
The following program contains a forward reference to the label `done`.

    Address    Assembly
    0          LI $t0, 7
    1          BR.AL done
    2          ADDI $t0, -1
    3          done: LI $t1, 0

**Label Resolution:**

- **Pass 1:** The assembler records `done` at address 3.
- **Pass 2:** The assembler calculates the PC-relative offset from the instruction after the branch.

    Offset = 3 - (1 + 1) = 1

The assembler encodes `BR.AL done` using an offset of 1.

### Experiment (Constraint Change)

**What changed:** Your assembler becomes **one-pass**.

**What I expected:**
[What did you think would break?]
Changing from a two pass assembler to a one pass assembler would make forward references more difficult because the assembler might encounter a branch before knowing the target label's address. I expected this to cause problems when translating instructions that reference labels defined later in the program.

**What actually happened:**
[Which of your example programs no longer assembles, and why?]
The forward reference example would not assemble correctly using a basic one pass assembler because the branch references `done` before its address is known. The `countdown` program would also have this problem because it branches forward to the `done` label. Without a second pass or another method for resolving forward references, the assembler cannot immediately calculate the correct branch offsets.

**My interpretation:**
[What would a one-pass assembler have to do to handle forward references?]
A one pass assembler would need to keep track of unresolved forward references and update them once their labels are defined. This requires additional bookkeeping, while a two pass assembler simplifies the process by identifying all label addresses before encoding instructions.

### Comprehension Questions

1. Why are two passes the classic solution for label resolution?
Two passes allow the assembler to identify all label addresses before translating instructions into machine code. The first pass records the labels, and the second pass uses those addresses to resolve references, including labels defined later in the program.

2. What is the difference between an instruction mnemonic and a data
directive?
An instruction mnemonic represents an operation the processor executes, such as ADD or LOAD. A data directive tells the assembler how to organize or store data in memory, such as using .word to define data values. 

3. What should the assembler do when it sees an opcode that is not in
your opcode table?
The assembler should report an error when it encounters an instruction that is not defined in the opcode table. It should identify the invalid instruction and its location so the programmer can correct it before generating machine code.

---

## Mission 08 · Validation

**Date completed:** 12/17/2026
**Final checkpoint passed:** [Yes / No]

### Read First

No new reading. This mission proves the whole spec holds together.

### Big Idea

A design is only real when a program written in it can be encoded into
bits and executed by hand.

### Deliverables

1. Choose **one** target program that includes at least one branch
(`countdown` is recommended) and write it in your assembly language.
The `countdown` program initializes a counter at 7 and decreases it until it reaches 0. It uses comparison and conditional branching to control the loop.

    LI $t0, 7
    LI $t1, 0

loop:
    CMP $t0, $t1
    BR.EQ done
    ADDI $t0, -1
    BR.AL loop

done:

2. Hand-assemble it. Produce a table with one row per instruction:

| Address | Assembly | Machine code (binary) | Machine code (hex) |
|---|---|---|---|
| 0 | LI $t0, 7 | 011010000111 | 687 |
| 1 | LI $t1, 0 | 011011000000 | 6C0 |
| 2 | CMP $t0, $t1 | 001110110000 | 3B0 |
| 3 | BR.EQ done | 100001000010 | 842 |
| 4 | ADDI $t0, -1 | 011110111111 | 7BF |
| 5 | BR.AL loop | 100000111100 | 83C |

3. Hand-execute at least **six instructions**. Show the state after each
instruction:

| Step | PC | Instruction executed | Registers changed | Memory changed | Notes |
|---|---|---|---|---|---|
| 1 | 0 | LI $t0, 7 | $t0 = 7 | None | Initialize countdown counter; next PC = 1 |
| 2 | 1 | LI $t1, 0 | $t1 = 0 | None | Initialize comparison value; next PC = 2 |
| 3 | 2 | CMP $t0, $t1 | None | None | Compare 7 and 0; not equal; flags updated; next PC = 3 |
| 4 | 3 | BR.EQ done | None | None | 7 ≠ 0; branch not taken; next PC = 4 |
| 5 | 4 | ADDI $t0, -1 | $t0 = 6 | None | Decrease counter from 7 to 6; next PC = 5 |
| 6 | 5 | BR.AL loop | None | None | Unconditional branch to loop; next PC = 2 |

**Remaining Execution:**

The loop continues, decreasing $t0 from 6 to 0. Each iteration executes CMP, BR.EQ, ADDI, and BR.AL until the counter reaches zero.

When $t0 = 0, CMP identifies that $t0 and $t1 are equal. BR.EQ then branches to the done label at address 6, ending the program.

Reaching the `done` label at address 6 marks the end of the hand-execution demonstration. The M-12 does not define a HALT instruction, so this represents the completion of the demonstrated program rather than a processor halt.

**Final State:**

- $t0 = 0
- $t1 = 0
- PC = 6
- Memory unchanged

4. State the final result and confirm it matches what the program should
do.
The countdown program successfully decreases the counter from 7 to 0. When the counter reaches zero, the comparison sets the equal condition, causing BR.EQ to branch to the done label. The final value of $t0 is 0, which matches the expected result.

### Consistency Checklist

Before submitting, verify:

- [x] Every mnemonic in my assembled program appears in my Mission 03 opcode table
- [x] Every register I used appears in my Mission 04 register table
- [x] Every addressing mode I used appears in my Mission 05 table
- [x] Every branch condition I used appears in my Mission 06 table
- [x] My hand-assembled binary matches my Mission 03 format diagrams
- [x] The hand-execution reaches the correct answer

### Experiment (Final Constraint Change)

**What changed:** Your instructor gives you a **fifth target program**:
`count_ones(x)` — count the number of 1 bits in a 12-bit value.

**What I expected:**
[What did you think your ISA would need?]
I expected the M-12 to support `count_ones(x)` using its existing bitwise, arithmetic, and branching instructions. ANDI could isolate individual bits, SRL could shift the value to examine the next bit, and ADDI could increase a counter when a bit is set.

**What actually happened:**
[Write `count_ones` in your ISA, or identify the missing capability.]
The M-12 can execute `count_ones(x)` using its existing instructions. The program examines each bit, increases a counter when the bit equals 1, and shifts the value right until no bits remain.

The 12-bit input value is initially stored in $s0.

    LI $s1, 0
    LI $t1, 0

loop:
    CMP $s0, $t1
    BR.EQ done

    MOV $t0, $s0
    ANDI $t0, 1
    CMP $t0, $t1
    BR.EQ skip
    ADDI $s1, 1

skip:
    SRL $s0, 1
    BR.AL loop

done:

The final count is stored in $s1. No additional instructions are required.

**My interpretation:**
[What did designing an ISA *before* knowing every program teach you about
real-world instruction sets that grow extensions over time?]
Designing an ISA before knowing every possible program shows why flexibility is important. New programs may require capabilities that were not considered during the original design. Real world instruction sets sometimes add extensions to support new operations or improve efficiency while maintaining compatibility with existing programs.

### Comprehension Questions

1. Which target program came closest to being impossible in your ISA? Why?
The `sum_array` program came closest to being impossible because it requires accessing eight consecutive memory locations while keeping track of the running total and loop counter. The 12 bit instruction limit made memory addressing challenging, so register indirect addressing was necessary to make the program practical.

2. What is the single decision you would change if you started over?
If I started over, I would consider using more than four general purpose registers. Although four registers helped keep the instruction encoding simple, programs like sum_array required all four for different tasks. Having additional registers would provide more flexibility, but it would also require more bits to identify them.

3. What does "Turing complete" mean, and is the M-12 Turing complete?
Turing complete means a system can theoretically perform any computable computation, given enough time and memory. The M-12 supports arithmetic, memory access, and conditional branching, but its finite memory prevents it from being strictly Turing complete. It can still execute the required programs within its limitations.

---

## Final Reflection

**Length:** 400–700 words total. Complete prose. No bullet points.

### Prompt 1: The Trade-Off Spiral

You made eight decisions, and later decisions kept forcing you to revisit
earlier ones. **Describe the most important revision you made and why the
constraint forced it.** What does this tell you about why real instruction
sets look the way they do?

### My Response

One of the most important changes I made while designing the M-12 involved how the processor accesses memory. Initially, I thought using a 12 bit instruction would provide enough space for the operations and information the computer needed. Once I started dividing those bits between opcodes, registers, and immediate values, I realized how quickly that space became limited.
The M-12 needed to support at least 256 memory locations, which requires 8 bits for an address. Including that address directly in an instruction would leave very little room for anything else. To solve this problem, I chose register indirect addressing, allowing a register to hold the memory address instead.
This decision also affected how I designed the instruction formats. I used separate formats for register operations, immediate values, memory access, and branching.
This experience helped me understand why real instruction sets involve so many trade offs. Every design choice affects another part of the architecture, and sometimes a simpler instruction requires additional steps to accomplish the same task.


### Prompt 2: From Lecture to Design

You studied ISAs in class before this project. **What did you know about
instruction sets that turned out not to matter when you had to design one?
What did you not know that turned out to matter most?**

### My Response

Throughout this course, I learned how instruction sets work and why certain design decisions are made. Using MIPS in zyBooks helped me understand registers, arithmetic instructions, memory access, and branching. I also learned about instruction formats and how binary values represent different operations. However, when designing the M-12, I realized that knowing how these concepts work is different from deciding how to organize them into a new instruction set.
One thing that mattered less than I expected was remembering the exact MIPS instruction names and formats. Since I was creating my own ISA, I could choose different instructions as long as they were consistent and supported the required programs.
What mattered most was understanding how each decision affected the others. Choosing the number of registers influenced the encoding, while the instruction size limited how memory addresses and immediate values could be represented. This project helped me better understand the reasoning behind the architectural trade offs we studied in class.


### Prompt 3: The Honest Limitation

You never built this machine. You never watched its datapath move or its
decoder fire. **What could still be wrong with your ISA that paper design
cannot reveal?** What would a real construction or simulator expose?

### My Response


Although I designed the M-12 instruction set and tested a program by hand, I did not build the processor or create a simulator. Because of this, there could still be problems that are difficult to identify through documentation alone. For example, the instruction formats may appear correct on paper, but an actual implementation could reveal issues with decoding instructions, updating registers, accessing memory, or handling branches.
Another possible limitation involves how the processor handles special cases. Negative numbers, arithmetic overflow, and memory boundaries could behave differently than expected if the hardware were not designed correctly. Testing these situations in a simulator would help identify problems that might not appear during a simple hand execution exercise.
Building or simulating the M-12 would also allow me to test all four required programs more thoroughly instead of relying mainly on written examples. I could verify that instructions execute in the correct order, register values change as expected, and memory operations work consistently.
This project helped me understand that designing an instruction set is an important first step, but testing an implementation is necessary to confirm that the design works as intended.


---

## Submission Checklist

Before submitting, confirm:

- [ ] All eight mission sections complete
- [ ] Every mission has its required tables and diagrams
- [ ] Every mission has a documented constraint-change experiment
- [ ] Every mission's comprehension questions are answered in my own words
- [ ] Mission 08 hand-assembly and hand-execution tables are complete
- [ ] The Consistency Checklist in Mission 08 is checked
- [ ] Final reflection is 400–700 words in complete prose
- [ ] This file is committed and pushed to GitHub
- [ ] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only read an instruction set, you read a spec. If you can
> justify why every bit is where it is, you designed one."

# A Beginner's Guide to Fracture
This document will give you a step-by-step overview of the process by which Fracture decompiles a binary. It will also provide links to the important files, functions, variables, etc. in each step for those wanting a deeper understanding.

* [Step 1 - Important LLVM Classes](#step1)
* [Step 2 - Initialization and Command Line Parsing](#step2)

<a name="step1"></a>
## Step 1 - Important LLVM Classes
#### Important Code:
* [llvm/lib/MC/**MCInst.cpp**](https://github.com/llvm-mirror/llvm/blob/master/lib/MC/MCInst.cpp)
 * [llvm/include/llvm/MC/**MCInst.h**](https://github.com/llvm-mirror/llvm/blob/master/include/llvm/MC/MCInst.h)
* [llvm/lib/CodeGen/**MachineInstr.cpp**](https://github.com/llvm-mirror/llvm/blob/master/lib/CodeGen/MachineInstr.cpp)
 * [llvm/inlcude/llvm/CodeGen/**MachineInstr.h**](https://github.com/llvm-mirror/llvm/blob/master/include/llvm/CodeGen/MachineInstr.h)
* [llvm/lib/CodeGen/**MachineBasicBlock.cpp**](https://github.com/llvm-mirror/llvm/blob/master/lib/CodeGen/MachineBasicBlock.cpp)
 * [llvm/include/llvm/CodeGen/**MachineBasicBlock.h**](https://github.com/llvm-mirror/llvm/blob/master/include/llvm/CodeGen/MachineBasicBlock.h)
* [llvm/lib/CodeGen/**MachineFunction.cpp**](https://github.com/llvm-mirror/llvm/blob/master/lib/CodeGen/MachineFunction.cpp)
 * [llvm/include/llvm/CodeGen/**MachineFunction.h**](https://github.com/llvm-mirror/llvm/blob/master/include/llvm/CodeGen/MachineFunction.h)
* [llvm/lib/IR/**BasicBlock.cpp**](https://github.com/llvm-mirror/llvm/blob/master/lib/IR/BasicBlock.cpp)
 * [llvm/include/llvm/IR/**BasicBlock.h**](https://github.com/llvm-mirror/llvm/blob/master/include/llvm/IR/BasicBlock.h)
* [llvm/lib/IR/**Function.cpp**](https://github.com/llvm-mirror/llvm/blob/master/lib/IR/Function.cpp)
 * [llvm/include/llvm/IR/**Function.h**](https://github.com/llvm-mirror/llvm/blob/master/include/llvm/IR/Function.h)
* [llvm/lib/IR/**Module.cpp**](https://github.com/llvm-mirror/llvm/blob/master/lib/IR/Module.cpp)
 * [llvm/include/llvm/IR/**Module.h**](https://github.com/llvm-mirror/llvm/blob/master/include/llvm/IR/Module.h)

#### Description:
In order to decompile into IR, Fracture must utilize some important LLVM classes. These classes are how LLVM represents code at various levels of abstraction. We will not go into much detail, but it is important to have a basic understanding of each. From lowest-level to highest-level they are as follows:

* `MCInst`: Contains the opcode and operand list for a particular instruction. Very much target-specific. LLVM can convert an MCInst directly into machine code.
* `MachineInstr`: Similar to the MCInst, contains the opcode and operand list for a particular instruction, and is target-specific. However, it contains additional information as well, such as an instruction descriptor which stores attributes of the instruction.
* `MachineBasicBlock`: Contains a list of MachineInstr's.
* `MachineFunction`: Contains a list of MachineBasicBlock's. Also contains all the target-specific information required to compile to that target.
* `BasicBlock`:
* `Function`:
* `Module`:

<a name="step2"></a>
## Step 2 - Initialization and Command Line Parsing
#### Important Code:
* [tools/fracture-cl/**fcracture-cl.cpp**](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp)
  * [global variables and command line options](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L87-L112)
  * [main()](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L808)
  * [initializeCommands()](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L792)
  * [loadBinary()](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L129)
* [lib/Commands/**Commands.cpp**](https://github.com/draperlaboratory/fracture/blob/master/lib/Commands/Commands.cpp)
  * [include/Commands/**Commands.h**](https://github.com/draperlaboratory/fracture/blob/master/include/Commands/Commands.h)
  * [runShell()](https://github.com/draperlaboratory/fracture/blob/master/lib/Commands/Commands.cpp#L342)

#### Description:
Fracture begins by calling some [LLVM initialization functions](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L829-L835). It then uses an [LLVM command line parsing function](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L840) to get the input file name, as well as handle any options specified. Next, Fracture's internal commands are initialized using [`initializeCommands`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L792).

At this point, Fracture loads the input file into the global variable[`TempExectuable`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L93) using the [`loadBinary`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L129) function. [`loadBinary`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L129) also initializes the global MCDirector, Disassembler, and Decompiler, which we will come to later.

Now the main initialization phase is over. [`main`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L808) passes control off to the [`runShell`](https://github.com/draperlaboratory/fracture/blob/master/lib/Commands/Commands.cpp#L342) function of the Commands class. [`runShell`](https://github.com/draperlaboratory/fracture/blob/master/lib/Commands/Commands.cpp#L342) continually prompts the user for input, processes that input, and calls the appropriate command functions from [fracture-cl.cpp](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp). Note: the Commands class enables piping in the Fracture command line using the '>', '<', and '|' operators.



## *STILL IN PROGRESS*
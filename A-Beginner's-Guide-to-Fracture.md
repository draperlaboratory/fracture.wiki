# A Beginner's Guide to Fracture
This document will give you a step-by-step overview of the process by which Fracture decompiles a binary. It will also provide links to the important files, functions, variables, etc. in each step for those wanting a deeper understanding.

* [Step 1 - Important LLVM Classes](#step1)
* [Step 2 - Initialization and Command Line Parsing](#step2)
* [Step 3 - Disassembly](#step3)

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

* `MCInst`: Contains the target-specific opcode and operand list for a particular instruction. LLVM can convert an MCInst directly into machine code.
* `MachineInstr`: Similar to the MCInst, contains the opcode and operand list for a particular instruction, and is target-specific. However, it contains additional information as well, such as an instruction descriptor which stores attributes of the instruction.
* `MachineBasicBlock`: Contains a list of MachineInstr's.
* `MachineFunction`: Contains a list of MachineBasicBlock's. Also contains all the target-specific information required to compile to that target.
* `SDNode`: (SelectionDAG too? SDValue?) 
* `BasicBlock`:
* `Function`:
* `Module`:

<a name="step2"></a>
## Step 2 - Initialization and Command Line Parsing
#### Important Code:
* [fracture/tools/fracture-cl/**fcracture-cl.cpp**](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp)
  * [global variables and command line options](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L87-L112)
  * [main()](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L808)
  * [initializeCommands()](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L792)
  * [loadBinary()](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L129)
* [fracture/lib/Commands/**Commands.cpp**](https://github.com/draperlaboratory/fracture/blob/master/lib/Commands/Commands.cpp)
  * [fracture/include/Commands/**Commands.h**](https://github.com/draperlaboratory/fracture/blob/master/include/Commands/Commands.h)
  * [runShell()](https://github.com/draperlaboratory/fracture/blob/master/lib/Commands/Commands.cpp#L342)

#### Description:
Fracture begins by calling some [LLVM initialization functions](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L829-L835). It then uses an [LLVM command line parsing function](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L840) to get the input file name, as well as handle any options specified. Next, Fracture's internal commands are initialized using [`initializeCommands`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L792).

At this point, Fracture loads the input file into the global variable[`TempExectuable`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L93) using the [`loadBinary`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L129) function. [`loadBinary`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L129) also initializes the global MCDirector, Disassembler, and Decompiler, which we will come to later.

Now the main initialization phase is over. [`main`](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp#L808) passes control off to the [`runShell`](https://github.com/draperlaboratory/fracture/blob/master/lib/Commands/Commands.cpp#L342) function of the Commands class. [`runShell`](https://github.com/draperlaboratory/fracture/blob/master/lib/Commands/Commands.cpp#L342) continually prompts the user for input, processes that input, and calls the appropriate command functions from [fracture-cl.cpp](https://github.com/draperlaboratory/fracture/blob/master/tools/fracture-cl/fracture-cl.cpp). Note: the Commands class enables piping in the Fracture command line using the '>', '<', and '|' operators.

<a name="step3"></a>
## Step 3 - Disassembly
#### Important Code:
* [fracture/lib/CodeInv/**Disassembler.cpp**](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp)
 * [fracture/include/CodeInv/**Disassembler.h**](https://github.com/draperlaboratory/fracture/blob/master/include/CodeInv/Disassembler.h)
 * [private member variables](https://github.com/draperlaboratory/fracture/blob/master/include/CodeInv/Disassembler.h#L170-L183)
 * [constructor](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp#L23)
 * [disassemble()](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp#L78)
 * [decodeBasicBlock()](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp#L106)
 * [decodeInstruction()](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp#L142)

#### Description:
The first step in the trip from binary to IR is disassembly. Fracture disassembles one function at a time using [`disassemble`](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp#L78). The [`Funtions`](https://github.com/draperlaboratory/fracture/blob/master/include/CodeInv/Disassembler.h#L175) member variable keeps track of all the functions that have been disassembled so far. If the current function has already been encountered, simply return it. If not, create an empty MachineFunction and add it to [`Funtions`](https://github.com/draperlaboratory/fracture/blob/master/include/CodeInv/Disassembler.h#L175). Then add MachineBasicBlock's to the MachineFunction, using [`decodeBasicBlock`](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp#L106). Do this until an invalid block is hit, the block exceeds the .text section, or (hopefully) the block ends in a return from the function.

[`decodeBasicBlock`](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp#L106) works by adding MachineInst's to a MachineBasicBlock, until a terminating branch instruction has been reached (which, by definition, is the end of the basic block). This MachineBasicBlock is what is then added to the MachineFunction. The MachineInst's are generated by calling [`decodeInstruction`](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp#L142).

[`decodeInstruction`](https://github.com/draperlaboratory/fracture/blob/master/lib/CodeInv/Disassembler.cpp#L142) works by using the LLVM disassembler class: [MCDisassembler](https://github.com/llvm-mirror/llvm/blob/master/include/llvm/MC/MCDisassembler.h). This class is used to obtain an MCInst representation of the current instruction. The MCInst is then manually converted into a MachineInstr. This MachineInstr is what is added to the MachineBasicBlock.

So the MCDisassembler was used to build MCInst's, which were then used to build MachineInstr's, which were then used to build MachineBasicBlock's, which were then used to build a MachineFunction. We have gone from pure binary to a target-specific representation of a function in LLVM.

## *STILL IN PROGRESS*
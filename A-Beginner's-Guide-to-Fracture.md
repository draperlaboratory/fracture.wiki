# A Beginner's Guide to Fracture
This document will give you a step-by-step overview of the process by which Fracture decompiles a binary. It will also provide links to the important files, functions, variables, etc. in each step for those wanting a deeper understanding.

## Step 1 - Initialization and Command Line Parsing
#### Important Files and Functions:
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
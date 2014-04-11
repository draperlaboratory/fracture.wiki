# = Current Plan =

The current plan is to take our completed prototype tools and integrate them into a toolchain which can be read by Colin O'Halloran's C to Z translation program. This step is divided into 2 major milestones:

 1. Create LLVM Intermediate Representation (IR) Bitcode which can be read properly by the LLVM C Backend (CBE). 
 2. Update the CBE to support the C to Z translation program.

## == Completed Prototype Tools ==

 * '''dish''' --- the dish tool is an interactive shell which allows us to work with the binaries. It has basic disassembly and decompilation functionality, as follows:
  * ? --- Help
  * cfg --- Build and display a call flow graph (using machine code)
  * decompile --- Run the decompiler engine on the specified code offset
  * disassemble --- Disassemble the code at the specified offset.
  * dump --- Hex dump tool.
  * sections --- Print sections from PE/COFF or ELF file.
  * symbols --- Print symbols from a specific section.
 * '''fracture-tblgen''' --- This is a TableGen implementation of an "Inverse Directed Acyclic Graph (DAG) Selector" which is explained in some detail on the xxxx and the [wiki:TableGen-walkthrough How TableGen Works] pages. This program uses the LLVM {{{.td}}} files to create a giant byte array of instructions to decode machine specific instructions and convert them into LLVM IR instructions.
 * '''fracture-llc''' --- This is a llc implementation of the C Backend (CBE). You run it on a working {{{.ll}}} file extension and it creates a C file representation of that LLVM IR. 

## == Detailed Plan Objectives ==

These tasks break down as follows:

 1. Create LLVM Intermediate Representation (IR) Bitcode which can be read properly by the LLVM C Backend (CBE). (2-3 Months, starting 8/20/2013)
  a. ''CFG'' --- Improve our call flow graphs so that they are complete for test programs. (2-3 weeks) 
  a. ''Generalize'' --- Remove any SelectionDAG Nodes (SDNodes) or structures which are specific to a target architecture. (2-4 weeks)
  a. ''IR'' --- Convert SDNodes to IR Bitcode objects using the standard LLVM libraries. (2 weeks)
  a. ''Emit'' --- Emit bitcode files and iterate until the CBE is working. (1-2 weeks). 
 2. Update the CBE to support the C to Z translation program. (2-3 Months, starting 10/20/2013)
  a. ''Loops'' --- Emit Do and While loop structures. (2 weeks)
  a. ''Conditionals'' --- Emit If statement structures. (2 weeks)
  a. ''No GOTO'' --- Eliminate use of goto in the output. (Unknown time)
  a. ''No Recursion'' --- Eliminate use of recursion in the output. (Unknown time)
  a. ''Iterate'' --- Eliminate problems discovered by the C to Z tool syntax checker. (Unknown time)

These timelines are based on approximate 60% utilization of one full-time employee (3 days per week). They also include code maintenance (documentation, bug fixing, and regression tests). 

There are several known hard problems on these tasks, and we may come across additional unknown hard problems. Therefore, we may not complete the above tasks in the given order, and the specific implementation details may be a blended solution to more than one of the tasks at the same time. The hard problems we are aware of are as follows:

 * CFG reconstruction is a known-intractable problem because of Indirect Control Flow (ICT). See the disasm.pdf attachment.
 * Abstracting the stack from a specific target architecture to the LLVM stack representation may lose important information. We will have to determine how to preserve the semantic properties of the target architecture stack in our LLVM representation of the program (probably through annotations). 
 * The CBE is very primitive. It will take time to figure out how best to meet the above objectives. We believe we will likely have to create an abstract syntax tree (AST), which is generated from C when compiling, in order to complete this task. There are also a number of known hard-problems in terms of recovering the loop and conditional structures. 

Our approach to solving these problems relies on the expectation that the code we are analyzing is well-formed and generated from formal specifications. We intend to solve any problems we encounter either through manual intervention or by creating heuristic rules. 

# = Software Architecture = 

  '''NOTE: Work in Progress!

# = Original Plan (and Comments) =

The original plan was divided up into multiple smaller tools. At the time, we did not know what LLVM had already implemented. Things that were removed from the final tool were crossed out. The time estimates are also still present but were wildly underestimated. 

a. ~~ Binary Extractor (fracture-xtract) -- Possibly GPL encumbered code to get binary file into a unified format. ~~ --- ''Included as library in LLVM (sans some missing bits we didn't need)''
 * Extract text, data, bss, and other file format specific sections into a generic data structure
  1. Prototype system which extracts only the minimum necessary structures (2-4 wks)
  2. Determine what the appropriate structure should be (1-2wks)
  3. Implement system with the final structure (2wks)
 * ~~ Save to a readable file format (2wks) ~~ (Note: may not be necessary if combined with the instruction decoder). --- ''It wasn't necessary''
b. Instruction Decoder (fracture-dec) -- LLVM machine instruction decoder, interprets machine instructions.
 * Learn the llvm-mc framework (2-3wks). 
 * Get basic instruction decoding working using llvm-mc framework (2-4 wks). 
 * ~~Read fracture-xtract output. (1-2wks)~~
 * ~~If symbols, decode each function, else decode entry point. (1wks).~~ --- ''Did not implement.''
 * Get basic call flow graph walking working (2-4wks). 
 * ~~Get basic dead code detection working. (2-4wks). ~~ --- ''Did not implement.''
 * Iterate more advanced versions of the previous 2 (2wks each iteration). 
c. "Machine Code Lexer" (machine language -> IR, fracture-lex) -- Note: Must preserve the ability for the code to call/jmp to any line of code, so each resultant line needs a label with the original in-memory instruction address. Converts machine instructions into LLVM-IR. --- ''This is now the "Inverse Directed Acyclic Graph (DAG) Selector" component inside of dish.''
 * Learn the llvm-IRBuilder framework (2-4wks).
 * Get basic Interpretation/Tokenize instructions (2wks).
 * ~~Produce IR code generators (2wks).~~ --- ''Did not implement, this turned out not to be necessary as we had to do Selection DAG nodes instead.''
 * Iterate over the above to add additional instructions (2 wks each).
 * ~~select useful LLVM optimizations (2wks).~~ --- '' Did not implement. It's too early and optimizations make the code harder to debug.''
d. ~~IR -> C-Flat (fracture-lift) Produces Cflat code. ~~ --- ''We resurrected LLVM's C backend to implement this part, so none of the following was done.''
 * ~~Generate abstract syntax trees/CFGs of the IR and simplify/raise the code further. (2-4wks). ~~
 * ~~Switch to a more abstract stack (2wks). ~~
 * ~~Convert variables from registers to local vars (2wks). ~~
 * ~~Interpret indirect jumps, etc (2-4 wks). ~~
 * ~~Perform other difficult dissassembly transformations (2wks each). ~~
 * ~~Callback to b and c to do additional decoding and analysis (this feedback loop is necessary). (2-4wks).~~

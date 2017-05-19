# Welcome to the Tools_BEAMnrcc wiki!
## Intent
These are tools that i have been using in one form or another since grad school. This subset provides basic functionality to create and manage BEAMnrcc input files in preparation for execution. There are others which i can upload as time provides.

In my simulations, i always end up with numerous permutations of input files. Using the GUI is great for creating a template, but the windows quickly become confusing for me when running more than two or three similar simulations. This set of tools allows for simple management of execution and restarts.

A workflow may look like this:
1. Create a template using the GUI.

    Create and compile the accelerator.

    Create a representative .egsinp file.

2. Convert that input file into a template. For example, switch the SSD from "100" to the string "PUTSSDHERE".
3. Write a Mathematica script to create different input files. In the example, replace the placeholder with the desired SSD and save under a unique filename.
4. Create the batch file.
5. Set all new files to "First Pass".
6. Set initial number of histories.
7. Execute the batch file. (Click, command line, or in Mathematica using StartProcess)
8. Set all files to "Restart".
9. Set Final number of histories.
10. Execute the batch file.

Automating these steps saves me a lot of clicking. But mostly i can avoid mistakes and confusion.

There are similar functions for running the BEAMdp

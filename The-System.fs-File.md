A copy of BlastForth's *system.fs* file should be placed (along with the *system* folder) in the root folder of every project you create.  *System.fs* includes all other necessary files and configures the development environment.
It is designed to be easy to read and understand, so that you can customize BlastForth to the needs of each particular project.

This page will walk you through *system.fs* and explain what each part does.  The file itself can be viewed here:  
https://github.com/WildChild83/BlastForth/blob/main/system.fs

# Project Attributes

`1 megabytes make SizeOfROM`  
Well that's a funny way to define a constant!

And actually, that's all `make` is: an alias for `constant`.  In fact you can change `make` to `constant` and it will work just the same.  The issue is that `constant` normally creates a number that is visible from the Sega Genesis at runtime, but the cross-compiler does not exist yet (it is "included" further down), so we cannot yet define "normal" constants.  The numbers in the Project Attributes section are only visible on the host machine at compile time, so to avoid confusion, the word `make` was chosen to distinguish them from `constant`.

`true make DEBUG`  

`true make Verbose`  

`true make Optimization`  

`128 bytes make StackSize`  
` 64 bytes make ReturnStackSize`  
` 64 bytes make FloatStackSize`  
` 32 bytes make ExceptionStackSize`  

`16 make DMAQueueItems`  

`false make FloatStack`  

`false make FlooredDivision`  

# Sega ROM Header

# The "Next" Mechanism

# Floating-Point Stack

# Sound Driver

# Default Video Configuration

# Program Entry Point

### User Code entry point

### System Start-Up: Assembly part

### System Start-Up: Forth part


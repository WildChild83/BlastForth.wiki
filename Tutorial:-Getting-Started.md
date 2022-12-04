# BlastForth for Beginners

### 1) Acquire the BlastForth source code.

Since you're reading this, you've probably already done this step.

### 2) Install the Gforth compiler.

Linux users should be able to install the "gforth" package from their distro's repositories. Mac and Windows users can download the appropriate installer from here:  
https://www.complang.tuwien.ac.at/forth/gforth/Snapshots/current/

Once installed, open a terminal window and execute the command `gforth`. Once inside the Gforth environment, try typing the following phrase and pressing Enter (making sure to leave a space between each character):

`2 3 + .`

This sequence tells the interpreter to push a "2" then a "3" onto the stack, add them together, and type the result back to you. If everything comes back "ok" then you have successfully coded in the Forth language. Type the word `bye` and press Enter to leave the Gforth environment.

### 3) Read the book *Starting Forth* by Leo Brodie.

Now that you have a working Forth on your computer, you need to learn how to use it!

Use Gforth to work through the code exercises in the book, which can be read online for free:  
https://www.forth.com/starting-forth/

### 4) Install a Genesis/Megadrive emulator.

If you're ready to start writing your own software for the Sega Genesis, then I'm going to assume you know how to use an emulator.

### 5) Get a decent text editor.

You can use any editor you want to, so use the one you feel most comfortable with.  Whatever you use should at least have syntax highlighting for the Forth programming language. "Gedit" is a good option, as it is lightweight, simple, and cross-platform:  
https://wiki.gnome.org/Apps/Gedit

### 6) Build a BlastForth project.

Ok then. Here we go:

- Create a new folder for your project. We'll call it *Project* for now.
- Copy both the *system.fs* file, and the *system* folder, from the *BlastForth* folder into the *Project* folder you just created.
- Create a new text file in your *Project* folder. Call it *main.fs* or something.
- Type the following code, exactly as it appears, into your new file:

```
include system.fs
Forth definitions
    
: entry
    ." Hello, world!"
    begin again ;

romfile: test.gen
```

Note the space between `."` and `Hello,` between `:` and `entry`, and between `again` and `;`. These spaces are all mandatory.

Now open a terminal in your *Project* folder and execute the following command:

`gforth main.fs`

This will produce the file *test.gen* in your *Project* folder, which can be launched and tested with any Genesis emulator. It can also be run on real hardware with an Everdrive or ROM burner.

### 7) Run your program.

Launch *test.gen* in your emulator. If using Gens, for instance:

`gens test.gen`

If the machine says "hello" to you, then you have just Blasted Forth!

### 8) How the "hello world" program works.

`include system.fs`  
This is the first line of executable code in every program you write. It tells the interpreter to parse the *system.fs* file and initialize the BlastForth development environment.

`Forth definitions`  
A Forth system contains hundreds or thousands of words, and these words are organized into "glossaries."  The default glossary contains the most commonly-used words and is simply called "Forth." The phrase `Forth definitions` tells the interpreter where to find the definitions of the words it parses, and tells the compiler where to put new definitions. Other glossaries also exist, such as `Assembler` which contains the built-in assembler, and `z80` which contains words related to the sound driver.

It is good programming practice for each source file to indicate which glossary its words belong to. This indication must come *after* any `include` statements, because included files might change the current glossary to something else.

`: entry`  
Specifies the entry point of your application.  The `:` (colon) marks the beginning of a *colon definition* and places the interpreter into *compilation state*.  Everything between `: entry` and `;` (semicolon) is the runtime definition of `entry`.  When you launch your program, BlastForth first boots the system into a useable state, then it calls `entry` and your code is in control from there.

`." Hello, world!"`  
This phrase consists of two parts: the `."` is one parseable token, and `Hello, world!"` is the other. In the Forth language, ALL tokens must be separated by spaces.  As a result, quoted strings are always preceded by a single space, and this space is NOT part of the string itself.

If you remove the initial space then the interpreter will treat `."Hello,` as a single word, resulting in an "undefined word" error.

`begin again ;`  
"Begin" marks the beginning of a loop, and "again" causes an unconditional jump back to "begin." Thus the phrase `begin again` produces an infinite loop. You will eventually expand this into your "main program loop." The `;` (semicolon) marks the end of the current colon definition and returns the interpreter to *interpretation state.*

If `entry` returns to its caller then a runtime exception will be thrown (when in debug mode) or the system soft-resets (in release mode).

`romfile: test.gen`  
This tells the interpreter to write your compiled program to the specified disk file, free it from memory, and exit the host environment. It is always the last statement in your code.


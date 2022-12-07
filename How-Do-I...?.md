BlastForth is a Forth *cross-compiler* for a ROM-based console system.  This necessarily makes it different from traditional *native* Forths which run exclusively from RAM.  Traditional Forths distinguish between Standard Words, which execute when interpreting and compile when compiling, and Immediate Words, which always execute regardless of the current state.  But with BlastForth this distinction is a bit more complicated: the host compiler *cannot* execute the words you write because they are defined for the M68k CPU architecture, not for x86_64 or whatever your PC uses.

Instead of Standard and Immediate words, BlastForth distinguishes between "target" and "host" words.  The *host machine* is the desktop or laptop PC you are developing your program with, and the *target machine* is the Sega Genesis/Megadrive.  Host machine words are analogous, but NOT identical, to Immediate words, and target machine words are analogous but not identical to Standard words.  Many of the core Forth words have two separate versions: the target version, which compiles itself into the output ROM file when encountered by the text parser, and the host version, which executes immediately.  If a target word appears outside of a target colon definition, the compiler will abort with an error message.  As a result, many of the otherwise Standard Forth words like `2swap` and `d=` are *compile-only* words in BlastForth.

A small number of words, such as `+`, `and`, and `cells`, check whether they are inside a target colon definition or not, and automatically invoke the appropriate version of themselves (host or target).  These are called *state-smart words.*

The `{` and `}` (curly brackets) operators switch between the host and target versions of various words.  Any code enclosed in `{..}` uses the host machine's versions of the words within.

# How do I execute code at compile time?

You can think of `{..}` as signifying that the words inside are to be *executed immediately*, instead of being compiled into the ROM file.

# How do I create an immediate word?

Enclose the word's entire definition inside `{` and `}` (curly brackets).  Here are some examples:
```
\ multiply a number by a pre-defined constant
{ : entities ( n -- n' ) entity * ; }

\ display the current size of the output binary
{ : .filesize ( -- ) cr ." Current ROM size: " romspace hex. ; }

\ display the host machine's stack contents
{ : host.s ( -- ) cr ." Host stack: " .s ; }
```

The above examples all use the *host machine's* versions of the words `*`, `cr`, `hex.`, `.s`, and also `:` and `;`.

# How do I create my own Defining Words?

# How do I create a state-smart word?





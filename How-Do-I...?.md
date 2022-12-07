BlastForth is a Forth *cross-compiler* for a ROM-based console system, which necessarily makes it different from a traditional *native* Forth running exclusively from RAM.  Traditional Forths distinguish between Standard Words, which execute when interpreting and compile when compiling, and Immediate Words, which always execute regardless of the current state.  But with BlastForth it's a bit more complicated: there are many words the interpreter *cannot* execute because they are defined for the M68k CPU architecture, not for x86_64 or whatever your PC uses.

Instead of Standard and Immediate words, BlastForth distinguishes between "target" and "host" words.  The *target machine* is the Sega Genesis/Megadrive, and the *host machine* is the desktop or laptop PC you are developing your program with.  Target machine words are analogous, but NOT identical, to Standard words, and host machine words are analogous but not identical to Immediate words.  Many of the core Forth words have two different definitions: the target version, which compiles its execution token into the output ROM file when encountered by the text parser, and the host version which executes immediately.  The compiler aborts with an error message if a target word appears outside of a target colon definition.  As a result, many of the otherwise Standard Forth words like `2swap` and `d=` are *compile-only* words in BlastForth.

A small number of words, such as `+`, `and`, and `cells`, check whether they are inside a target colon definition or not, and automatically invoke the appropriate version of themselves.  These are called *state-smart* words.  Any word defined with `constant`, `variable`, `value`, or `defer` is automatically state-smart.

The `{` and `}` (curly bracket) operators switch between the host and target versions of various words.  Any code enclosed in `{..}` uses the host machine's versions of the words within.

# How do I create an Immediate Word?

Enclose the word's entire definition inside `{` and `}` (curly brackets), thereby creating a *host machine* word.  Here are some examples:
```
\ multiply a number by a pre-defined constant when interpreting
{ : entities ( n -- n' ) entity * ; }

\ display the current size of the output binary
{ : .filesize ( -- ) cr ." Current ROM size: " romspace hex. ; }

\ display the host machine's stack contents
{ : host.s ( -- ) cr ." Host stack: " .s ; }
```

The above examples all use the host machine's versions of the words `*`, `cr`, `."`, `hex.`, `.s`, and also `:` and `;`.

To define a host word that compiles a "literal" into a target colon definition:  
```
{ : 2^x ( u -- u' ) 1 swap lshift } literal { ; }
```

Notice that `literal` is NOT enclosed in `{..}`, indicating `2^x` is a *host* word that invokes the *target* version of `literal`.  This technique is the BlastForth equivalent of *"postpone"* in a native Forth.

# How do I create a State-Smart Word?

Define the word twice, once for the host machine and once for the target, and combine the two definitions with `host/target:`.  For example:  
```
{ :noname 1 swap lshift ; }
:noname 1 swap lshift ;
host/target: 2^x
```

The word `:noname` creates an anonymous definition and leaves its execution token ("xt") on the stack. The host version is enclosed in `{..}` (curly brackets).

`host/target:` expects a target xt on top of the stack and a host xt underneath.

The target definition can also be implemented in assembly using `anon`:  
```
{ :noname 1 swap lshift ; }
anon 1 # d1 move, tos d1 lsl, d1 tos move, next
host/target: 2^x
```

The above technique is how BlastForth defines several core words like `+`, `cell+`, `and`, and `or`.

# How do I create a State-Smart Compiling Word?

# How do I create my own Defining Words?

# How do I create an Alias?

Use `synonym` or `aka` ("also known as").

```
: 2^x ( u -- u' ) 1 swap lshift ;     aka 2^

synonym  2^power  2^x
```

In this example, `2^` and `2^power` are both synonyms of `2^x`.  You can use `aka` multiple times to define multiple synonyms if you want to; it always references the most-recently-created word.

# How do I make a Subroutine Call in Assembly?




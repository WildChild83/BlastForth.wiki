BlastForth is a *cross-compiling* Forth for a ROM-based console system, which necessarily makes it different from a traditional *native* Forth running exclusively from RAM.  Traditional Forths distinguish between Standard Words, which execute when interpreting and compile when compiling, and Immediate Words, which always execute regardless of the current state.  But with BlastForth it's a bit more complicated: there are many words the interpreter *cannot* execute because they are defined for the M68k CPU architecture, not for x86_64 or whatever your PC uses.

Instead of Standard and Immediate words, BlastForth distinguishes between "target" and "host" words.  The *target machine* is the Sega Genesis/Megadrive, and the *host machine* is the desktop or laptop PC you are developing your program with.  Target machine words are analogous, but NOT identical, to Standard words, and host machine words are analogous but not identical to Immediate words.  The compiler aborts with an error message if a target word appears outside of a target colon definition.  As a result, many of the otherwise Standard Forth words like `2swap` and `d=` are *compile-only* words in BlastForth.

Many of the core Forth words have two different definitions: a target version which compiles its execution token into the output ROM file when encountered by the text parser, and a host version which executes immediately.  The `{` and `}` (curly bracket) operators switch between the host and target definitions of various words.  Any code enclosed in `{..}` uses the host machine's definitions of the words within.

A small number of words, such as `+`, `and`, and `cells`, check whether they are inside a target colon definition or not, and automatically invoke the appropriate version of themselves.  These are called *state-smart* words.  Any word defined with `constant`, `variable`, `value`, or `defer` is automatically state-smart.

# Contents

[How do I create an Immediate Word?](#how-do-i-create-an-immediate-word)  
[How do I create a State-Smart Word?](#how-do-i-create-a-state-smart-word)  
[How do I create a Compiling Word?](#how-do-i-create-a-compiling-word)  
[How do I create my own Defining Words?](#how-do-i-create-my-own-defining-words)  
[How do I create words with Non-Default Semantics?](#how-do-i-create-words-with-non-default-semantics)  
[How do I create an Alias?](#how-do-i-create-an-alias)  
[How do I make Subroutine Calls in Assembly?](#how-do-i-make-subroutine-calls-in-assembly)  
[How do I Jump into the Middle of an Assembly Routine?](#how-do-i-jump-into-the-middle-of-an-assembly-routine)  
[How do I make my own Throw Codes?](#how-do-i-make-my-own-throw-codes)  
[How do I use my own Custom Memory Allocator?](#how-do-i-use-my-own-custom-memory-allocator)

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

[↑ Contents ↑](#contents)  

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

[↑ Contents ↑](#contents)  

# How do I create a Compiling Word?

[↑ Contents ↑](#contents)  

# How do I create my own Defining Words?

[↑ Contents ↑](#contents)  

# How do I create words with Non-Default Semantics?

Words like `s"` and `if` have distinct *compilation* and *execution* semantics.  That is, they perform one function at compile time in order to perform a related but different function at run time.  This is accomplished by first defining the execution semantics as a normal target word, then defining the compilation semantics as a host word that compiles the target word.

Here is BlastForth's definition of `do`:
```
code (do) ( lim i -- ) ( R: -- lim i ) [sp]+ -[rp] move, tos rpush, tos pull, next  
{ : do ( -- 0 dest ) comp-only (do) 0 romspace ; }  
```

First the word `(do)` (in parentheses) is defined using `code`.  This is the *execution semantics*, or run time behavior, of `do`, which moves the loop parameters to the Return Stack. It is identical to any other target word.  Execution semantics can be defined using `code` or `:`, whichever is preferable.

Next the word `do` is defined as a *host* word, enclosed in `{..}`.  This is the *compilation semantics*, or compile time behavior, of `do`.  It invokes `comp-only` to verify it is being used within a target colon definition, and then it invokes `(do)`, which appends the execution semantics to the ROM file.  Finally it pushes the "loop system" onto the stack, to be consumed by `loop`'s compilation semantics.

Using this technique it is possible to create a word with whatever behavior you can imagine.  A word can even have *multiple* execution semantics for different circumstances if you really need such a thing.

[↑ Contents ↑](#contents)  

# How do I create an Alias?

Use `synonym` or `aka` ("also known as").

```
: 2^x ( u -- u' ) 1 swap lshift ;     aka 2^

synonym  2^power  2^x
```

In this example, `2^` and `2^power` are both synonyms of `2^x`.  You can use `aka` multiple times to define multiple synonyms if you want to; it always references the most-recently-created word.

[↑ Contents ↑](#contents)  

# How do I make Subroutine Calls in Assembly?

There are several different methods for assembly routines to invoke other routines.  You will need to account for the type of jump you're performing, and the type of word you're jumping into.

For a simple one-way jump, the assembler provides the macro-instructions `primitive,` for unconditional jumps and `primitive?,` for conditional jumps.  Both instructions take the destination address as a stack argument, and they calculate displacement as necessary and assemble whatever machine instruction is most efficient.  `primitive?,` also expects a condition code above the destination address.

`primitive,` *( addr -- )*  
`primitive?,` *( addr cc -- )*  

For a subroutine call and subsequent return, use the `subroutine,` macro-instruction with a destination address.  The 68k CPU does not have a conditional subroutine instruction, so you will have to nest the `subroutine,` inside an `if..endif` to call a routine conditionally.  The routine being called must end with a `return, end` sequence, instead of `next`, in order to return to the caller.  `return,` assembles the machine instruction, and `end` tells the interpreter to stop assembling and resume "normal" interpretation.

`subroutine,` *( addr -- )*  

To jump to a `code` word, use `'` (tick) to get the word's execution token ("xt"), followed by `>body` to get the data field address which contains the machine instructions:  

`... ' some-word >body primitive, ...`  
`... ' other-word >body z= primitive?, ...`  

As always, ensure the stack and `tos` (top-of-stack) register are in a valid state before making the jump.

To jump to or call a `rawcode` word, simply type the word followed by the appropriate macro-instruction:

`... some-routine primitive, ...`  
`... something-else gt= primitive?, ...`  
`... another-thing subroutine, ...`  

Since `code` words end with `next` instead of `return,` you should never use `subroutine,` to call a `code`.  You can only call a `rawcode` that contains a `return,` instruction.

`primitive,` and `primitive?,` should only be used with a `rawcode` if it ends with `next`.

Finally there is `execute,` which invokes an execution token ("xt") similarly to the Forth-language word of the same name.  It *cannot* be used with a `rawcode`, because a `rawcode` doesn't have an xt, and you do not use `>body` in this case.  Both `code` words and `:` colon definitions can be invoked this way, but control cannot return to the caller.  `execute,` is a jump, not a call.

`execute,` *( xt -- )*  

`... ' fm/mod execute, ...`  
`... ' init-audio execute, ...`

Bear in mind that `execute,` generates *three* machine instructions, making it slower than the other macro-instructions which only generate *one*.  Therefore `execute,` is only useful for invoking `:` colon definitions.  For `code` words it is better to use the `' ... >body` method described above.

[↑ Contents ↑](#contents)  

# How do I Jump into the Middle of an Assembly Routine?

Use `end` followed immediately by a `rawcode` definition at the intended destination:  
```
code some-word ( -- )
    tos push,   an-address [#] tos move,   end
rawcode alt-some-word ( n -- )
    tos  another-address [#] move,   tos pull,   next
```

In this example, `some-word` performs a couple machine instructions and then *falls through* into `alt-some-word`, which completes the operation and invokes `next`.  Another assembly routine can jump right into `alt-some-word` and perform only the second half of the operation using `primitive,` or `primitive?,`, as described in the previous answer.  `some-word` and `alt-some-word` are technically two different word definitions (hence the use of `end`), but they behave as a single word with an "alternate entry" point for assembly routines.  A `:` colon definition can invoke `some-word` just like any other word, but not `alt-some-word`, because colon definitions cannot invoke `rawcode` words.

Note that `alt-some-word` *must* be defined with `rawcode` and not with `code`, because `code` would insert a *code field pointer* into the middle of an assembly routine.  Since code field pointers are not machine instructions, you cannot "fall through" into a `code` word; only into a `rawcode` word.

You can define `some-word` as a `rawcode` and/or replace the `next` with a `return, end` sequence if such is the desired behavior.

[↑ Contents ↑](#contents)  

# How do I make my own Throw Codes?

[↑ Contents ↑](#contents)  

# How do I use my own Custom Memory Allocator?

Copy the file *system/allocate.fs* to somewhere in your Project folder, rename it if you wish, and then find the line in the *system.fs* file that says `include system/allocate.fs` and edit it to point to your new file.  You can now make whatever changes you wish to the default memory allocator.  It is better to make gradual changes to the existing allocator, rather than develop a new one from scratch, because you won't be able to compile and test your program without a working allocator.

At a minimum, a memory allocator must define the following words:  
`allocate` `free` `resize` `allocation` `free-memory` `pad` `pad-size`

The word `init-memory` is called during system start-up, so you should define it as well and give it whatever start-up code you need.  If your allocator somehow *doesn't* need initialization, then either give `init-memory` an empty definition, or remove the `init-memory` call from the start-up routine in the *system/finalize.fs* file.

[↑ Contents ↑](#contents)  


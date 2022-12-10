This reference contains all the words provided by BlastForth.

Forth environments use a *dual stack* machine architecture.  The *Data Stack* holds the numbers that get passed as arguments to the various words, and it also holds the return values produced by those words.  The *Return Stack* holds the return addresses of nested subroutine calls.  The use of a dual-stack architecture means there is no need to allocate a "stack frame," nor push registers, when a word invokes another word.  This makes subroutine calls very fast.

Since the Data Stack is the primary structure the programmer works with, it is usually just called "the stack." 

This reference uses a *stack effect notation* of the form *( operands -- results )*, where "operands" represents the items on the stack before the word is invoked, and "results" shows the state of the stack after the word returns.  The operands and results portions both have the top-of-stack item on the right and deeper items toward the left.

Unless otherwise noted, BlastForth's words are *"compile only"* and cannot be used in interpretation state.  The words in the *Defining Words* section are an exception to this rule.

# Contents

[Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
[Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  
[Comments](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#comments)  
[Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
[Bitwise Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#bitwise-operators)  
[Comparators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#comparators)  
[Flow Control](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#flow-control)  
[Memory Operations](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#memory-operations)  
[Defining Words](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#defining-words)  
[String Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#string-operators)  
[Alphanumeric Index](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

# Data Stack Manipulators

<a id="swap">`swap` *( a b -- b a )*  
Exchange the top two stack items.

`dup` *( a -- a a )*  
*Duplicate* the topmost stack item, leaving the copy on top of the item copied.

`drop` *( a -- )*  
*Drop* the topmost stack item (pop it and discard the value).

`over` *( a b -- a b a )*  
Copy the second-to-top item, making the copy the new top-of-stack item.

`nip` *( a b -- b )*  
Discard the second-to-top stack item.  Equivalent to `swap drop`.

`tuck` *( a b -- b a b )*  
Copy the topmost item, making the copy the *third* stack item.  Equivalent to `swap over`.

`rot` *( a b c -- b c a )*  "rote"  
*Rotate* the third-to-top item to the top of the stack.

`-rot` *( a b c -- c a b )*  "minus rote"  
*Reverse rotate* the topmost stack item to the third position.

`2swap` *( a1 a2 b1 b2 -- b1 b2 a1 a2 )*  "two swap"  
`2dup` *( a1 a2 -- a1 a2 a1 a2 )*  "two doop"  
`2drop` *( a1 a2 -- )*  "two drop"  
`2over` *( a1 a2 b1 b2 -- a1 a2 b1 b2 a1 a2 )*  "two over"  
`2nip` *( a1 a2 b1 b2 -- b1 b2 )*  "two nip"  
`2tuck` *( a1 a2 b1 b2 -- b1 b2 a1 a2 b1 b2 )*  "two tuck"  
`2rot` *( a1 a2 b1 b2 c1 c2 -- b1 b2 c1 c2 a1 a2 )*  "two rote"  
`-2rot` *( a1 a2 b1 b2 c1 c2 -- c1 c2 a1 a2 b1 b2 )*  "minus two rote"  
`2-rot` is a synonym of `-2rot`  
Analogous to their single-cell counterparts, these words operate on double-cell (64-bit) numbers.

`?dup` *( a --  0 | a a )*  "question dup"  
Duplicate the topmost stack item if and only if it is non-zero.

`third` *( a b c -- a b c a )*  
Copy the thirdmost item to the top of the stack.

`fourth` *( a b c d -- a b c d a )*  
Copy the fourthmost item to the top of the stack.

`pick` *( xn..x0  n -- xn..x0  xn )*  
Copy the *nth* item to the top of the stack.  `1 pick` is equivalent to `over` and `0 pick` is equivalent to `dup`.

`roll` *( xn..x0  n -- xn-1..x0  xn )*  
Rotate the *nth* item to the top of the stack.  `2 roll` is equivalent to `rot`, `1 roll` to `swap`, and `0 roll` is a null operation.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# Return Stack Manipulators

`>r` *( n -- ) ( R: -- n )*  "to R"  
Move the topmost item on the Data Stack to the top of the Return Stack.

`r>` *( -- n ) ( R: n -- )*  "R from"  
Move the topmost item on the Return Stack back to the Data Stack.

`r@` *( -- n ) ( R: n -- n )*  "R fetch"  
*Copy* the topmost Return Stack item, leaving the Return Stack unmodified.

`rdrop` *( R: n -- )*  "R drop"  
Discard the topmost Return Stack item.

`2>r` *( a1 a2 -- ) ( R: -- a1 a2 )*  "two to R"  
`2r>` *( -- a1 a2 ) ( R: a1 a2 -- )*  "two R from"  
`2r@` *( -- a1 a2 ) ( R: a1 a2 -- a1 a2 )*  "two R fetch"  
`2rdrop` *( R: a1 a2 -- )*  "two R drop"  
Move double-cell numbers to and from the Return Stack.

`rsecond` *( -- n1 ) ( R: n1 n2 -- n1 n2 )*  "R second"  
Copy the second-to-top Return Stack item to the Data Stack.

`rthird` *( -- n1 ) ( R: n1 n2 n3 -- n1 n2 n3)*  "R third"  
Copy the thirdmost Return Stack item to the Data Stack.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# Comments

`(` *( -- )*  "paren"  
Begin a *block comment* that is terminated with a `)`.  Everything between `(` and `)` is ignored by compiler.  The `(` *must* have one or more whitespace characters immediatly following it.  If it is not followed by whitespace, as in `(emit)` for instance, then the `(` is understood to be part of a name and not a comment.

`\` *( -- )*  "backslash"  
Begin a *line comment*.  The compiler discards everything between `\` and the end of the line.  Like `(`, the `\` must be immediately followed by whitespace in order to be a comment.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# Arithmetic Operators

`+` *( n1 n2 -- n' )*  "plus"  
Add the top two stack items together, leaving their sum on the stack.

`-` *( n1 n2 -- n' )*  "minus"  
Subtract the top item from the second-to-top item (*n'*=*n1*-*n2*).

`negate` *( n -- n' )*  "negate"  
Perform arithmetic (two's complement) inversion on the top stack item.

`d+` *( d1lo d1hi  d2lo  d2hi -- d'lo d'hi )*  "D plus"  
*Double-cell* addition: add two double-cell (64-bit) numbers and return the double-cell result.

`d-` *( d1lo d1hi  d2lo  d2hi -- d'lo d'hi )*  "D minus"  
*Double-cell* subtraction: subtract *d2* from *d1* and return the double-cell result.

`dnegate` *( dlo dhi -- d'lo d'hi )*  "D negate"  
*Double-cell* negation: *d'* is the arithmetic inverse of *d*.

`m+` *( dlo dhi  n -- d'lo d'hi )*  "M plus"  
*Mixed* addition: add a *signed* number to a double-cell (64-bit) number.

`um+` *( dlo dhi  u -- d'lo 'dhi )*  "U M plus"  
*Unsigned mixed* addition: add an unsigned number to a double-cell number.

`under+` *( n1 n2 n3 -- n' n2 )*  "under plus"  
Add the top-of-stack to the thirdmost item, making the secondmost item the new top-of-stack.

`under-` *( n1 n2 n3 -- n' n2 )*  "under minus"  
Subtract the top-of-stack from the thirdmost item, making the secondmost item the new top-of-stack.

`*` *( n1 n2 -- n' )*  "star"  
Multiply two single-cell (32-bit) numbers, producing a single-cell result.  Works on both signed and unsigned numbers.

`m*` *( n1 n2 -- dlo dhi )*  "M star"  
*Mixed* multiplication: multiply two signed single-cell numbers, producing a signed double-cell result.

`um*` *( u1 u2 -- udlo udhi )*  "U M star"  
*Unsigned mixed* muliplication: multiply two unsigned single-cell numbers, producing an unsigned double-cell result.

`um/mod` *( udlo udhi u -- umod uquot )*  "U M slash mod"  
Perform 64/32-bit *unsigned* division.  Divide double-cell number *ud* by *u*, returning the quotient and modulus.

`fm/mod` *( dlo dhi n -- mod quot )*  "F M slash mod"  
Perform 64/32-bit *signed floored* division.  The quotient is always rounded toward negative infinity and the *modulus* takes the sign of the divisor.

`sm/rem` *( dlo dhi n -- rem quot )*  "S M slash rem"  
Perform 64/32-bit *signed symmetric* division.  The quotient is rounded toward zero and the *remainder* takes the sign of the dividend.

`u/` *( u1 u2 -- quot )*  "U slash"  
`/f` *( n1 n2 -- quot )*  "slash F"  
`/s` *( n1 n2 -- quot )*  "slash S"  
Perform 32-bit *unsigned, floored,* or *symmetric* division and return the quotient.

`umod` *( u1 u2 -- umod )*  "U mod"  
`mod` *( n1 n2 -- mod )*  "mod"  
`rem` *( n1 n2 -- rem )*  "rem"  
Perform 32-bit *unsigned, floored,* or *symmetric* division and return the modulus/remainder.

`u/mod` *( u1 u2 -- umod uquot )*  "U slash mod"  
`/mod` *( n1 n2 -- mod quot )*  "slash mod"  
`/rem` *( n1 n2 -- rem quot )*  "slash rem"  
Perform 32-bit *unsigned, floored,* or *symmetric* division and return both the quotient and the modulus/remainder.

`u*/` *( u1 u2 u3 -- uquot )*  "U star slash"  
`*/f` *( n1 n2 n3 -- quot )*  "star slash F"  
`*/s` *( n1 n2 n3 -- quot )*  "star slash S"  
Multiply *u1/n1* by *u2/n2* producing a double-cell intermediate result, then divide it by *u3/n3* producing a single-cell final result.  These words allows fractions to be implemented with integers only, without risk of overflow.

`u*/mod` *( u1 u2 u3 -- umod uquot )*  "U star slash mod"  
`*/mod` *( n1 n2 n3 -- mod quot )*  "star slash mod"  
`*/rem` *( n1 n2 n3 -- rem quot )*  "star slash rem"  
Like `*/` but these also return the modulus/remainder of the division operation.

`/` *( n1 n2 -- quot )*  "slash"  
`*/` *( n1 n2 n3 -- n' )*  "star slash"  
Depending on your Project Settings, these will either be aliases for `/s` and `*/s` (the default), or for `/f` and `*/f` if `FlooredDivision` is true.

`s>d` *( n -- dlo dhi )*  "S to D"  
Convert a signed *single*-cell number to a *double*-cell number.

`d>s` *( dlo dhi -- n )*  "D to S"  
Convert a *double*-cell number to a *single*-cell number.  Equivalent to `drop`.

`1+` *( n -- n' )*  "one plus"  
`2+` *( n -- n' )*  "two plus"  
`4+` *( n -- n' )*  "four plus"  
`8+` *( n -- n' )*  "eight plus"  
`1-` *( n -- n' )*  "one minus"  
`2-` *( n -- n' )*  "two minus"  
`4-` *( n -- n' )*  "four minus"  
`8-` *( n -- n' )*  "eight minus"  
Increment or decrement by a small power of 2.  These are faster than `+` and `-`.

`char+` and `byte+` are synonyms for `1+`.  
`char-` and `byte-` are synonyms for `1-`.  
`half+` and `half-` are synonyms for `2+` and `2-` respectively.  
`cell+` and `cell-` are synonyms for `4+` and `4-` respectively.  

`2*` *( n -- n' )*  "two star"  
`4*` *( n -- n' )*  "four star"  
`8*` *( n -- n' )*  "eight star"  
`2/` *( n -- n' )*  "two slash"  
`4/` *( n -- n' )*  "four slash"  
`8/` *( n -- n' )*  "eight slash"  
Multiply or divide by a small power of 2.  These are faster than `lshift` and `rshift`.

`halves` and `half/` are synonyms for `2*` and `2/` respectively.  
`cells` and `cell/` are synonyms for `4*` and `4/` respectively.  
`bytes`, `byte/`, `chars`, and `char/` are defined as null operations.  

`byte` *( -- 1 )*  "byte"  
`half` *( -- 2 )*  "half"  
`cell` *( -- 4 )*  "cell"  
Push a literal 1, 2, or 4 onto the stack.  Note that the word `char` is NOT a synonym for `byte`, as it is already has a defined behavior.  See the *String Operators* section for the definition of `char`.

`d1+` *( dlo dhi -- d'lo d'hi )*  "D one plus"  
`d1-` *( dlo dhi -- d'lo d'hi )*  "D one minus"  
`d2*` *( dlo dhi -- d'lo d'hi )*  "D two star"  
`d2/` *( dlo dhi -- d'lo d'hi )*  "D two slash"  
Modify a double-cell number by a small amount.

`log2` *( u -- u' )*  "log two"  
Return the *base-2* logarithm of an unsigned integer, truncated toward zero.

`log10` *( u -- u' )*  "log ten"  
Return the *base-10* logarithm of an unsigned integer, truncated toward zero.

`power2` *( u -- u' )*  "power two"  
Increase *u* to the nearest power-of-two.  If *u* is already a power-of-two then it is not changed.

`root2` *( u -- u' )*  "root two"  
Compute the *integer square root* of *u*.  The unsigned result is truncated toward zero.

`sqrt` is a synonym for `root2`.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# Bitwise Operators

`and` *( n1 n2 -- n' )*  "and"  
Logically "and" the arguments together and return the result.

`or` *( n1 n2 -- n' )*  "or"  
Perform an *inclusive* "or" operation.

`xor` *( n1 n2 -- n' )*  "xor"  
Perform an *exclusive* "or" operation.

`invert` *( n -- n' )*  "invert"  
Perform logical (one's complement) inversion.

`lshift` *( n u -- n' )*  "L shift"  
Logically shift *n* to the left by *u* bit positions.

`rshift` *( n u -- n' )*  "R shift"  
Logically shift *n* to the right by *u* bit positions.

`arshift` *( n u -- n' )*  "A R shift"  
*Arithmetically* shift *n* to the right, preserving the sign of *n*.

`dlshift` *( dlo dhi  u -- d'lo d'hi )*  "D L shift"  
Left shift the double-cell number *d* by *u* bit positions.

`drshift` *( dlo dhi  u -- d'lo d'hi )*  "D R shift"  
Right shift the double-cell number *d* by *u* bit positions.

`lrotate` *( n u -- n' )*  "L rotate"  
Perform a 32-bit leftward rotation of *n* by *u* bit positions.

`rrotate` *( n u -- n' )*  "R rotate"  
Perform a 32-bit rightward rotation of *n* by *u* bit positions.

`hlrotate` *( h u -- h' )*  "H L rotate"  
16-bit (*half*-cell) leftward rotation.

`hrrotate` *( h u -- h' )*  "H R rotate"  
16-bit (*half*-cell) rightward rotation.

`clrotate` *( c u -- c' )*  "C L rotate"  
8-bit (*char*) leftward rotation.

`crrotate` *( c u -- c' )*  "C R rotate"  
8-bit (*char*) rightward rotation.

`mux` *( n1 n2 mask -- n' )*  "mux"  
*Multiplex* two numbers; logically "and" *n2* with *mask*, and *n1* with the inverse of *mask*, and "or" the results together.

`demux` *( n mask -- n1 n2 )*  "demux"  
*De-multiplex* a number; *n2* is the logical "and" of *n* with *mask*, and *n1* is the "and" of *n* with the inverse of *mask*.

`true` *( -- flag )*  "true"  
Push a *true* flag onto the stack.  A true flag is a cell with all bits set.

`false` *( -- flag )*  "false"  
Push a *false* flag onto the stack.  A false flag has all bits cleared.

`flag` *( n -- flag )*  "flag"  
Convert *n* to a *well-formed flag* (all bits either set or cleared).  If *n* is non-zero convert it to a *true* flag, otherwise *false*.

`not` *( n -- flag )*  "not"  
If *n* is zero then return *true*, otherwise *false*.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# Comparators

`0=` *( n -- flag )*  "zero equal"  
Return *true* if *n* is zero, otherwise *false*.  Equivalent to `not`.

`0<>` *( n -- flag )*  "zero not equal"  
Return *true* if *n* is non-zero, otherwise *false*.  Equivalent to `flag`.

`0<` *( n -- flag )*  "zero less"  
`0<=` *( n -- flag )*  "zero less or equal"  
`0>` *( n -- flag )*  "zero greater"  
`0>=` *( n -- flag )*  "zero greater or equal"  
Return *true* if *n* meets the specified condition, otherwise *false*.

`d0=` *( dlo dhi -- flag )*  "D zero equal"  
`d0<>` *( dlo dhi -- flag )*  "D zero not equal"  
`d0<` *( dlo dhi -- flag )*  "D zero less"  
`d0<=` *( dlo dhi -- flag )*  "D zero less or equal"  
`d0>` *( dlo dhi -- flag )*  "D zero greater"  
`d0>=` *( dlo dhi -- flag )*  "D zero greater or equal"  
Compare a double-cell number to zero.

`=` *( n1 n2 -- flag )*  "equal"  
Return *true* if *n1* equals *n2*, otherwise *false.*

`<>` *( n1 n2 -- flag )*  "not equal"  
Return *true* if *n1* does not equal *n2*, otherwise *false.*

`<` *( n1 n2 -- flag )*  "less"  
Return *true* if *n1* is less than *n2*, otherwise *false*, comparing *signed* numbers.

`<=` *( n1 n2 -- flag )*  "less or equal"  
`>` *( n1 n2 -- flag )*  "greater"  
`>=` *( n1 n2 -- flag )*  "greater or equal"  
Perform a *signed* comparison of *n1* and *n2*.

`u<` *( u1 u2 -- flag )*  "U less or equal"  
`u<=` *( u1 u2 -- flag )*  "U less or equal"  
`u>` *( u1 u2 -- flag )*  "U greater"  
`u>=` *( u1 u2 -- flag )*  "U greater or equal"  
Perform an *unsigned* comparison of *u1* and *u2*.

`d=` *( d1lo d1hi d2lo d2hi -- flag )*  "D equal"  
`d<>` *( d1lo d1hi d2lo d2hi -- flag )*  "D not equal"  
`d<` *( d1lo d1hi d2lo d2hi -- flag )*  "D less"  
`d<=` *( d1lo d1hi d2lo d2hi -- flag )*  "D less or equal"  
`d>` *( d1lo d1hi d2lo d2hi -- flag )*  "D greater"  
`d>=` *( d1lo d1hi d2lo d2hi -- flag )*  "D greater or equal"  
`ud<` *( ud1lo ud1hi ud2lo ud2hi -- flag )*  "U D less"  
`ud<=` *( ud1lo ud1hi ud2lo ud2hi -- flag )*  "U D less or equal"  
`ud>` *( ud1lo ud1hi ud2lo ud2hi -- flag )*  "U D greater"  
`ud>=` *( ud1lo ud1hi ud2lo ud2hi -- flag )*  "U D greater or equal"  
Compare double-cell numbers.

`within` *( n lo hi -- flag )*  "within"  
Return *true* if *lo<=n<hi*, otherwise *false*.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# Flow Control

`if` *( n -- )*  
If *n* is non-zero, continue normal execution.  If *n* is zero, branch forward to a corresponding `else`, `then`, or `endif`.

`else` *( -- )*  
Branch forward to a corresponding `then` or `endif`.

`then` *( -- )*  
Resolve a forward branch and mark the end of a control structure.

`endif` is a synonym for `then`  
Some programmers find `if..else..endif` to be more natural than `if..else..then`.

`exit` *( -- )*  
Terminate execution of the current word and return to the calling word.  The address to return to is at the top of the Return Stack.  Usually placed inside an `if..then` structure to perform a conditional exit.

`ahead` *( -- )*  
Branch forward to a corresponding `then`.  This word exists because it is compiled by `else`, but programmers rarely ever use it directly.

`begin` *( -- )*  
Mark the origin of a `begin..again`, `begin..until`, or `begin..while..repeat` structure.

`again` *( -- )*  
Branch backward to the corresponding `begin`.  A `begin..again` structure is an infinite loop.

`until` *( n -- )*  
If *n* is non-zero, leave the control structure and continue normal execution.  If *n* is zero, branch backward to the corresponding `begin`.

`while` *( n -- )*  
If *n* is non-zero, continue normal execution.  If *n* is zero, branch forward to a corresponding `repeat` and leave the control structure.

`repeat` *( -- )*  
Branch backward to the corresponding `begin`, skipping past the intermediate `while`.

`do` *( limit index -- ) ( R: -- limit index )*  
Move the loop parameters *limit* and *index* to the Return Stack, and mark the origin of a `do..loop` structure.

`loop` *( R: limit index -- limit index' |  )*  
Increment *index* by 1.  If *index* equals *limit*, drop the loop parameters from the Return Stack and continue normal execution.  If *index* hasn't reached *limit* yet, branch backward to the corresponding `do` or `?do`.

`?do` *( limit index -- ) ( R: --  | limit index )*  "question do"  
Check *index* against *limit*.  If they are equal, drop them both and branch forward to a corresponding `loop`, `+loop`, or `-loop`, skipping past the loop entirely.  Otherwise perform the function of `do`.  

`+loop` *( n -- ) ( R: limit index -- limit index' |  )*  "plus loop"  
`-loop` *( n -- ) ( R: limit index -- limit index' |  )*  "minus loop"  
Similar to `loop` except the step value *n* is added to or subtracted from *index* instead of incrementing *index* by 1.  `+loop` adds *n* to *index* and `-loop` subtracts *n* from *index*.  `+loop` terminates the loop when *index* crosses the boundary between *limit minus 1* and *limit*, and `-loop` terminates when *index* crosses the boundary between *limit plus 1* and *limit*.  The use of negative step values is permitted but not recommended because it tends to make the program difficult to follow.

`unloop` *( R: limit index -- )*  
Discard the loop parameters from the Return Stack.  You must always remember to `unloop` before `exit`ing a word from inside a `do..loop`.  If you forget then the machine will interpret the *index* parameter as a return address and behave badly!

`leave` *( -- ) ( R: limit index -- )*  
Discard the loop parameters and branch forward to a corresponding `loop`, `+loop`, or `-loop`, terminating the loop prematurely.  This is equivalent to factoring the `do..loop` into its own word definition and performing `unloop exit`.

 `culminate` *( R: limit index -- limit index' )*  "culminate"  
`+culminate` *( R: limit index -- limit index' )*  "plus culminate"  
`-culminate` *( R: limit index -- limit index' )*  "minus culminate"  
`/culminate` *( R: limit index -- limit index' )*  "slash culminate"  
Similar to `leave` except these adjust the loop parameters so that the loop terminates at the end of the current iteration.  The current loop iteration continues and finishes normally.  Which version of `culminate` you should use depends on which type of `loop` you're in, and whether the step value is positive or negative.  Here are the guidelines:

- Use `culminate` with `loop`.  
- If the step value is *positive*, use `+culminate` with `+loop` and `-culminate` with `-loop`.  
- If the step value is *negative*, use `/culminate`.  

`bounds` *( addr u -- limit index )*  "bounds"  
Convert the memory range starting at address *addr* with length *u* bytes into a *limit* and *index* suitable as arguments to `do` or `?do`.  Equivalent to `over + swap`.

`case` *( value -- value )*  "case"  
Mark the beginning of a `case..endcase` structure.

`of` *( value test --  | value )*  "of"  
Compare *value* to *test*.  If they are equal, drop them both and continue execution.  If not equal, leave *value* on the stack and branch to a corresponding `endof`.

`of?` *( value condition --  | value )*  "of question"  
If *condition* is *true*, drop both arguments and continue execution.  If *false*, leave *value* on the stack and branch to a corresponding `endof`.

`endof` *( -- )*  "end of"  
Branch to the corresponding `endcase`.

`endcase` *( value -- )*  "end case"  
Drop *value* and continue execution, exiting the `case..endcase` structure.

*Example usage:*  
```
: title-menu ( selection-index -- )
    case
        0 of one-player endof
        1 of two-player endof
        2 of options    endof
        3 of credits    endof
        abort" Invalid selection"
    endcase ;
````

`[if]` *( n -- )*  "bracket if"  
`[else]` *( -- )*  "bracket else"  
`[then]` *( -- )*  "bracket then"  
`[endif]` *( -- )*  "bracket end if"  
Perform *conditional compilation.*  These words are executed immediately at compile time.  They can be used in both interpretation and compilation states.

*Example usage:*  
```
Debug [if]
    ... \ code to be compiled for debug version
[else]
    ... \ code to be compiled for release version
[endif]
```

`[defined]` *( "name" -- flag )*  "bracket defined"  
`[undefined]` *( "name" -- flag )*  "bracket undefined"  
Parse the next token from the input buffer and return a flag (true or false) indicating whether the token is a defined name or not.  The returned flag is typically passed as an argument to `[if]`.  These are executed immediately at compile time, and can be used in both interpretation and compilation states.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# Memory Operations

`@` *( addr -- n )*  "fetch"  
`h@` *( addr -- h )*  "H fetch"  
`c@` *( addr -- c )*  "C fetch"  
`2@` *( addr -- dlo dhi )*  "two fetch"  
*Fetch* an item from memory address *addr*.  The fetched item becomes the new top-of-stack item, replacing the address.  Different versions exist for fetching 32-bit *cells* (`@`), 16-bit *half cells* (`h@`), 8-bit *chars* (`c@`), and 64-bit *double cells* (`2@`).

`!` *( n addr -- )*  "store"  
`h!` *( h addr -- )*  "H store"  
`c!` *( c addr -- )*  "C store"  
`2!` *( dlo dhi addr -- )*  "two store"  
*Store* a stack item into memory at the given address.  The number of bytes written to memory depends on which version of store is used.

`sh@` *( addr -- n )*  "S H fetch"  
`sc@` *( addr -- n )*  "S C fetch"  
Fetch a half cell or char and *sign extend* it to a full 32-bit cell.

`+!` *( n addr -- )*  "plus store"  
`h+!` *( h addr -- )*  "H plus store"  
`c+!` *( c addr -- )*  "C plus store"  
`2+!` *( dlo dhi addr -- )*  "two plus store"  
*Add* a stack item to the number at the given memory address, and *store* the result at the address in memory.

`on` *( addr -- )*  "on"  
Set all bits at the given address to one.

`off` *( addr -- )*  "off"  
Clear all bits at the given address to zero.

`move` *( source destination u -- )*  "move"  
Perform a *block move* operation.  Copy *u* bytes from the region starting at *source* address to the region starting at *destination* address.  If the two regions overlap, `move` will ensure the data is copied correctly.

`cmove` *( source destination u -- )*  "C move"  
*Move characters* from *source* address to *destination* address.  `cmove` starts at low memory and works upward without checking for overlap, making it faster than `move` when copying small regions (less than 30 bytes or so).

`cmove>` *( source destination u -- )*  "C move up"  
*Move characters up* from *source* address to *destination* address.  `cmove>` starts at high memory and works downward, making it suitable for moving data upward in memory (i.e. when *destination* is greater than *source*).

`fill` *( addr u c -- )*  "fill"  
Store the character *c* into every byte in the region starting at address *addr* with length *u* bytes.

`erase` *( addr u -- )*  "erase"  
Fill the region described by *addr, u* with zeroes.

`blank` *( addr u -- )*  "blank"  
Fill the region described by *addr, u* with spaces.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# Defining Words

A *Defining Word* is a word that creates new words.  Certain words in this section parse the next token from the input buffer and either create a new word with that token as its name, or they expect the parsed name to already be defined.  This is annotated with a *"name"* in the Defining Word's stack comment.

Unless otherwise noted, the words in this section must be used in *interpretation state* (i.e. outside of another word's definition), not in *compilation state* (i.e. inside a colon definition or assembly primitive).

`create` *( "name" -- )*  "create"  
*Create* a new word named *"name"* and place its code field in ROM at the current position of the ROMspace pointer.  When invoked, the new word pushes its ROM address onto the Data Stack, allowing software to access whatever data is at that position in ROM.  This region of data is called the *data field* of the Created Word.  The "type" of the data depends on how the Created Word is used by other parts of the program.  All other Defining Words implicitly invoke `create`.

*Example usage:*  
`create base-stats  25 ,  50 ,  40 ,  10 ,`

`,` *( n -- )*  "comma"  
`h,` *( h -- )*  "H comma"  
`c,` *( c -- )*  "C comma"  
`2,` *( dlo dhi -- )*  "two comma"  
*Compile* the top-of-stack item into the *data field* in ROM of the most recent Created Word.  Different versions exist for compiling 32-bit *cells* (`,`), 16-bit *half cells* (`h,`), 8-bit *chars* (`c,`), and 64-bit *double cells* (`2,`).

`zeroes,` *( u -- )*  "zeroes comma"  
Append *u* bytes, all with a value of zero, to the data field of the most recent Created Word.

`chars[` *( "..]" -- )*  "chars bracket"  
`halves[` *( "..]" -- )*  "halves bracket"  
`cells[` *( "..]" -- )*  "cells bracket"  
Parse and compile a number from the input buffer, and repeat until a right bracket "]" token is encountered.  The compiler aborts with an error if a number is beyond the range of the specified data size, or if it encounters a token that isn't a valid number.

*Example usage:*  
`create base-stats  cells[ 25 50 40 10 ]`

`bytes[` is a synonym of `chars[`

`:` *( "name" -- )*  "colon"  
Create a new *colon definition* and switch the environment to *compilation state*.  Compile each subsequent word's address into the *data field* of the new colon definition (using `,`), until a `;` (semicolon) is encountered.  Once compiled, the new word can be invoked by other words like a "subroutine call."

*Example usage:*  
`: checkpoint ( n -- ) start-location !   rings @ 50 >= if bonus-stage endif ;`

`;` *( -- )*  "semicolon"  
Finalize the currently-compiling colon definition, and switch the environment back to *interpretation state*.  `;` is a *compile-only word*, which means it can only occur in *compilation state*.

`code` *( "name" -- )*  "code"  
Create a new *assembly primitive* and make `Assembler` the current glossary.  The body of an assembly primitive is constructed using the built-in assembler instead of the Forth compiler, but otherwise a primitive is invoked by other words exactly like a colon definition.

*Example usage:*  
`code #object ( index -- addr ) 4 # tos lsl, objects # tos add, next`  

*See [exists in the future] for more information on using the assembler.*

`rawcode` *( "name" -- )*  "raw code"  
Create an new assembly subroutine.  The difference from `code` is that a `rawcode` does not have a *code field* pointer in the program ROM.  Therefore *"name"* cannot be invoked from a Forth colon definition, but only from another assembly routine using the CPU's jump or branch instructions.  A `rawcode` will typically end with the CPU's return-from-subroutine instruction, unlike `code` primitives which end with the assembler macro `next`.

`constant` *( n "name" -- )*  "constant"  
Create a new *constant* and place *n* in the constant's data field.  When invoked, the new word pushes *n* onto the Data Stack.

*Example usage:*  
`7 constant max-speed`  
`... speed @ max-speed > if max-speed  speed ! endif ...`  

`buffer:` *( u "name" -- )*  "buffer colon"  
Create a new *RAM buffer*.  Place the current value of the RAMspace pointer into the buffer's *data field* and advance the pointer by *n* bytes.  When invoked, the buffer will push it's RAM address onto the stack for software to access, i.e. with `@` (fetch) or `!` (store).  All Defining Words that allot space in RAM implicitly invoke `buffer:`.

`variable` *( "name" -- )*  "variable"  
Create a new user variable.  A `variable` is a `buffer:` with one cell (4 bytes) allotted to it.

*Example usage:*  
`variable hitpoints`  
`: heal ( n -- ) hitpoints +! ;`  
`: damage ( n -- ) hitpoints @ swap - dup hitpoints ! 0< if die endif ;`  

`value` *( "name" -- )*  "value"  
Create a new user value.  A `value` is the same as a `variable`, except whereas a `variable` pushes its address when invoked, a `value` automatically fetches the number at its address and pushes that.  To assign a number to a `value`, use `to` as explained below.  Under certain circumstances a `value` might be more convenient than a `variable`.

*Example usage:*  
`value alive`  
`: die ( -- ) false to alive ;`  
`: mainloop ( -- ) begin alive while ... repeat ;`  

`hvariable` *( "name" -- )*  "H variable"  
`cvariable` *( "name" -- )*  "C variable"  
`2variable` *( "name" -- )*  "two variable"  
`hvalue` *( "name" -- )*  "H value"  
`cvalue` *( "name" -- )*  "C value"  
`2value` *( "name" -- )*  "two value"  
Allot RAM buffers of various widths.

`to` *( x "name" -- )*  "to"  
Store *x* at the address associated with *"name"*, which must have been previously defined as a `value`.  The number of bytes written to memory corresponds to the type of `value` that was used to define *"name"*.  If *"name"* is a `2value` then *x* is a double-cell number.  `to` is a compile-only word.

`+to` *( x "name" -- )*  "plus to"  
Similar to `to`, but this word *adds* its argument to the `value` associated with *"name"*.  `+to` is also a compile-only word.

`defer` *( "name" -- )*  "defer"  
Create a Deferred Word.  Allot one cell (4 bytes) of RAM to hold an *execution token* ("xt") which is executed whenever *"name"* is invoked.  Deferred Words are Forth's equivalent to "function pointers."

`is` *( xt "name" -- )*  "is"  
Store the given *xt* (execution token) at the address associated with *"name"*, which must have been previously defined with `defer`.  When *"name"* is invoked it will execute *xt*.  `is` is a compile-only word.

*Example usage:*  
`defer cpu-player`  
`: easy-ai ( -- ) ... ;`  
`: hard-ai ( -- ) ... ;`  
`: set-difficulty ( flag -- ) if ['] hard-ai else ['] easy-ai endif is cpu-player ;`  

`action-of` *( "name" -- xt )*  "action of"  
Return the *xt* that *"name"* is set to execute.  *"name"* must be a Deferred Word.  `action-of` is a compile-only word.

`defer@` *( xt1 -- xt2 )*  "defer fetch"  
Like `action-of`, but `defer@` takes its argument from the stack instead of parsing it from the input buffer.  *xt1* must be the execution token for a Deferred Word.  `defer@` is a compile-only word.

`defer!` *( xt1 xt2 -- )*  "defer store"  
Store *xt1* into the Deferred Word represented by *xt2*.  `defer!` is a compile-only word.

`'` *( "name" -- xt )*  "tick"  
Parse *"name"* from the input buffer and return its execution token *xt*.  `'` can only be used in interpretation state (i.e. outside of a colon definition).

`[']` *( "name" -- xt )*  "bracket tick"  
Parse *"name"* from the input buffer and return its execution token *xt*.  `[']` is a compile-only word.  Use `[']` when compiling and `'` when interpreting.

`>body` *( xt -- addr )*  "to body"  
Return the *data field address* of *xt*.  `>body` is a state-smart word: it can be used in both interpretation and compilation states.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# String Operators

Some of the words in this section display output in a terminal environment.  Any word that uses a terminal assumes the system is configured properly, as it is at initial start-up.  Once the background planes are repurposed as graphical displays the terminal words will have undefined behavior.  Words that don't access the terminal directly are always safe to use.

BlastForth does NOT use ASCII nor Unicode character codes.  It uses a custom character encoding scheme.

Unless otherwise noted, the words in this and all subsequent sections are *compile-only* words, and cannot be used in interpretation state.

`emit` *( c -- )*  "emit"  
Display the 8-bit character *c* on the terminal and advance the cursor one unit to the right.

`space` *( -- )*  "space"  
Emit one space to the terminal.  Equivalent to `bl emit`.

`spaces` *( n -- )*  "spaces"  
If *n* is greater than zero, emit *n* spaces to the terminal.

`type` *( addr u -- )*  "type"  
Display the string described by *addr, u* on the terminal and advance the cursor accordingly.

`cr` *( -- )*  "C R"  
Perform a *carriage return*.  Move the terminal cursor to the far left column and one row downward.

`page` *( -- )*  "page"  
Move the terminal cursor to the top left corner of the active plane and clear the plane to blank characters.

`char` *( "name" -- c )*  "char"  
Parse *"name"* from the input buffer and return the first character of *"name"*, discarding any subsequent characters.  `char` can only be used in *interpretation* state.

`[char]` *( "name" -- c )*  "bracket char"  
Parse *"name"* from the input buffer and return the first character of *"name"*, discarding any subsequent characters.  Use `[char]` when compiling and `char` when interpreting.

`bl` *( -- c )*  "B L"  
Push the character code for a *blank* (i.e. space) onto the stack.  Because the text parser uses whitespace as the delimiter between tokens, this is the only way for software to get the blank character. `bl` is a state-smart word and can be used in both interpretation and compilation states.

`s"` *( "text" -- addr u )*  "S quote"  
Parse *"text"*, delimited by a double quote (") character, from the input buffer and compile the string into the current colon definition.  When executed, push the string's starting address *addr* and length *u* onto the stack.  Note that a space must exist between the `s"` and the first character of the string.

*Example usage:*  
```
: item-name ( n -- addr u )
    case
        0 of s" potion" endof
        1 of s" key"    endof
        2 of s" torch"  endof
        abort" Invalid item index"
    endcase ;
```

`."` *( "text" -- )*  "dot quote"  
Similar to `s"`, except `."` types the string on the terminal display instead of pushing it onto the stack.  `."` is the standard way to display a message to the user.

`.(` *( "text" -- )*  "dot paren"  
Parse *"text"*, delimited by a *right parenthesis* character, and display the string immediately, at compile time, on the host machine's terminal.  Nothing is compiled into the ROM file.  `.(` is the standard way to display a message to the *programmer*.

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

# Alphanumeric Index

**Jump to:**
[**!**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#exclamation)
[**#**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#number)
[**$**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#dollar)
[**%**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#percent)
[**'**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#tick)
[**(**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#paren)
[**\***](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#star)
[**+**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#plus)
[**-**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#minus)
[**,**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#comma)
[**.**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#dot)
[**/**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#slash)
[**0**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#zero)
[**1**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#one)
[**2**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#two)
[**:**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#colon)
[**;**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#semicolon)
[**<**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#less-than)
[**=**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#equal)
[**>**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#greater-than)
[**?**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#question)
[**@**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#at)
[**\[**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#left-bracket)
[**\\**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#backslash)
[**\]**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#right-bracket)
[**{**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#left-curly)
[**}**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#right-curly)
[**~**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#tilde)  
[**A**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#a)
[**B**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#b)
[**C**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#c)
[**D**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#d)
[**E**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#e)
[**F**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#f)
[**G**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#g)
[**H**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#h)
[**I**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#i)
[**J**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#j)
[**K**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#k)
[**L**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#l)
[**M**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#m)
[**N**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#n)
[**O**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#o)
[**P**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#p)
[**Q**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#q)
[**R**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#r)
[**S**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#s)
[**T**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#t)
[**U**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#u)
[**V**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#v)
[**W**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#w)
[**X**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#x)
[**Y**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#y)
[**Z**](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#z)

[↑ Contents ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#contents)  

<h2 id="exclamation">!</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="number">#</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="dollar">$</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="percent">%</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="tick">'</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="paren">(</h2>  

`(` *( -- )*  "paren"  [Comments](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#comments)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="star">*</h2>  

`*` *( n1 n2 -- n' )*  "star"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="plus">+</h2>  

`+` *( n1 n2 -- n' )*  "plus"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="minus">-</h2>  

`-` *( n1 n2 -- n' )*  "minus"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
`-2rot` *( a1 a2 b1 b2 c1 c2 -- c1 c2 a1 a2 b1 b2 )*  "minus two rote"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`-rot` *( a b c -- c a b )*  "minus rote"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="comma">,</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="dot">.</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="slash">/</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="zero">0</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="one">1</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="two">2</h2>  

`2-rot` *( a1 a2 b1 b2 c1 c2 -- c1 c2 a1 a2 b1 b2 )*  "two minus rote"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`2>r` *( dlo dhi -- ) ( R: -- dlo dhi )*  "two to R"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  
`2drop` *( a1 a2 -- )*  "two drop"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`2dup` *( a1 a2 -- a1 a2 a1 a2 )*  "two doop"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`2nip` *( a1 a2 b1 b2 -- b1 b2 )*  "two nip"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`2over` *( a1 a2 b1 b2 -- a1 a2 b1 b2 a1 a2 )*  "two over"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`2r>` *( -- dlo dhi ) ( R: dlo dhi -- )*  "two R from"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  
`2r@` *( -- dlo dhi ) ( R: dlo dhi -- dlo dhi )*  "two R fetch"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  
`2rdrop` *( R: dlo dhi -- )*  "two R drop"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  
`2rot` *( a1 a2 b1 b2 c1 c2 -- b1 b2 c1 c2 a1 a2 )*  "two rote"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`2swap` *( a1 a2 b1 b2 -- b1 b2 a1 a2 )*  "two swap"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`2tuck` *( a1 a2 b1 b2 -- b1 b2 a1 a2 b1 b2 )*  "two tuck"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="colon">:</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="semicolon">;</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="less-than"><</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="equal">=</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="greater-than">></h2>  

`>r` *( n -- ) ( R: -- n )*  "to R"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="question">?</h2>  

`?dup` *( n --  | n n )*  "question doop"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="at">@</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="left-bracket">[</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="backslash">\</h2>  

`\` *( -- )*  "backslash"  [Comments](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#comments)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="right-bracket">]</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="left-curly">{</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="right-curly">}</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

<h2 id="tilde">~</h2>  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## A

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## B

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## C

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## D

`d+` *( d1lo d1hi d2lo d2hi -- d'lo d'hi )*  "D plus"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
`d-` *( d1lo d1hi d2lo d2hi -- d'lo d'hi )*  "D minus"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
`dnegate` *( dlo dhi -- d'lo d'hi )*  "D negate"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
`drop` *( a -- )*  "drop"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`dup` *( a -- a a )*  "doop"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## E

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## F

`fourth` *( a b c d -- a b c d a )*  "fourth"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## G

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## H

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## I

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## J

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## K

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## L

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## M

`m*` *( n1 n2 -- d'lo d'hi )*  "M star"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
`m+` *( dlo dhi n -- d'lo d'hi )*  "M plus"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## N

`negate` *( n -- n' )*  "negate"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
`nip` *( a b -- b )*  "nip"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## O

`over` *( a b -- a b a )*  "over"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## P

`pick` *( xn..x0 n -- xn..x0 xn )*  "pick"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## Q

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## R

`r>` *( -- n ) ( R: -- )*  "R from"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  
`r@` *( -- n ) ( R: -- n )*  "R fetch"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  
`rdrop` *( R: -- n )*  "R drop"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  
`roll` *( xn..x0 n -- xn-1..x0 xn )*  "roll"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`rot` *( a b c -- b c a )*  "rote"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`rsecond` *( -- n1 ) ( R: n1 n2 -- n1 n2 )*  "R second"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  
`rthird` *( -- n1 ) ( R: n1 n2 n3 -- n1 n2 n3 )*  "R third"  [Return Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#return-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## S

<a href="#swap"><code>swap</code> <em>( a b -- b a )</em>  "swap"</a>  Data Stack Manipulators
`swap` *( a b -- b a)*  "swap"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## T

`third` *( a b c -- a b c a )*  "third"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  
`tuck` *( a b -- b a b )*  "tuck"  [Data Stack Manipulators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#data-stack-manipulators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## U

`um*` *( u1 u2 -- ud'lo ud'hi )*  "U M star"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
`um+` *( dlo dhi u -- d'lo d'hi )*  "U M plus"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
`under+` *( n1 n2 n3 -- n1' n2 )*  "under plus"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  
`under-` *( n1 n2 n3 -- n1' n2 )*  "under minus"  [Arithmetic Operators](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#arithmetic-operators)  

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## V

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## W

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## X

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## Y

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  

## Z

[↑ Index ↑](https://github.com/WildChild83/BlastForth/wiki/Word-Reference#alphanumeric-index)  





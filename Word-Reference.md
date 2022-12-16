This reference contains all the words provided by BlastForth.

Forth environments use a *dual stack* machine architecture.  The *Data Stack* holds the numbers that get passed as arguments to the various words, and it also holds the return values produced by those words.  The *Return Stack* holds the return addresses of nested subroutine calls.  The use of a dual-stack architecture means there is no need to allocate a "stack frame," nor push registers, when a word invokes another word.  This makes subroutine calls very fast.

Since the Data Stack is the primary structure the programmer works with, it is usually just called "the stack." 

This reference uses a *stack effect notation* of the form *( operands -- results )*, where "operands" represents the items on the stack before the word is invoked, and "results" shows the state of the stack after the word returns.  The operands and results portions both have the top-of-stack item on the right and deeper items toward the left.

Unless otherwise noted, BlastForth's words are *"compile only"* and cannot be used in interpretation state.  The words in the *Defining Words* section are an exception to this rule.

# Contents

[Data Stack Manipulators](#data-stack-manipulators)  
[Return Stack Manipulators](#return-stack-manipulators)  
[Comments](#comments)  
[Arithmetic Operators](#arithmetic-operators)  
[Bitwise Operators](#bitwise-operators)  
[Comparators](#comparators)  
[Flow Control](#flow-control)  
[Memory Operations](#memory-operations)  
[Defining Words](#defining-words)  
[String Operators](#string-operators)  
[Alphanumeric Index](#alphanumeric-index)  

# Data Stack Manipulators

<a id="swap">`swap` *( a b -- b a )*  
Exchange the top two stack items.

<a id="dup">`dup` *( a -- a a )*  
*Duplicate* the topmost stack item, leaving the copy on top of the item copied.

<a id="drop">`drop` *( a -- )*  
*Drop* the topmost stack item (pop it and discard the value).

<a id="over">`over` *( a b -- a b a )*  
Copy the second-to-top item, making the copy the new top-of-stack item.

<a id="nip">`nip` *( a b -- b )*  
Discard the second-to-top stack item.  Equivalent to `swap drop`.

<a id="tuck">`tuck` *( a b -- b a b )*  
Copy the topmost item, making the copy the *third* stack item.  Equivalent to `swap over`.

<a id="rot">`rot` *( a b c -- b c a )*  "rote"  
*Rotate* the third-to-top item to the top of the stack.

<a id="minus-rot">`-rot` *( a b c -- c a b )*  "minus rote"  
*Reverse rotate* the topmost stack item to the third position.

<a id="2swap">`2swap` *( a1 a2 b1 b2 -- b1 b2 a1 a2 )*  "two swap"  
`2dup` *( a1 a2 -- a1 a2 a1 a2 )*  "two doop"  
`2drop` *( a1 a2 -- )*  "two drop"  
`2over` *( a1 a2 b1 b2 -- a1 a2 b1 b2 a1 a2 )*  "two over"  
`2nip` *( a1 a2 b1 b2 -- b1 b2 )*  "two nip"  
`2tuck` *( a1 a2 b1 b2 -- b1 b2 a1 a2 b1 b2 )*  "two tuck"  
`2rot` *( a1 a2 b1 b2 c1 c2 -- b1 b2 c1 c2 a1 a2 )*  "two rote"  
`-2rot` *( a1 a2 b1 b2 c1 c2 -- c1 c2 a1 a2 b1 b2 )*  "minus two rote"  
`2-rot` is a synonym of `-2rot`  
Analogous to their single-cell counterparts defined above, these words operate on double-cell (64-bit) numbers.

<a id="question-dup">`?dup` *( a --  0 | a a )*  "question dup"  
Duplicate the topmost stack item if and only if it is non-zero.

<a id="third">`third` *( a b c -- a b c a )*  
Copy the thirdmost item to the top of the stack.

<a id="fourth">`fourth` *( a b c d -- a b c d a )*  
Copy the fourthmost item to the top of the stack.

<a id="pick">`pick` *( xn..x0  n -- xn..x0  xn )*  
Copy the *nth* item to the top of the stack.  `1 pick` is equivalent to `over` and `0 pick` is equivalent to `dup`.

<a id="roll">`roll` *( xn..x0  n -- xn-1..x0  xn )*  
Rotate the *nth* item to the top of the stack.  `2 roll` is equivalent to `rot`, `1 roll` to `swap`, and `0 roll` is a null operation.

[↑ Contents ↑](#contents)  

# Return Stack Manipulators

<a id="to-r">`>r` *( n -- ) ( R: -- n )*  "to R"  
Move the topmost item on the Data Stack to the top of the Return Stack.

<a id="r-from">`r>` *( -- n ) ( R: n -- )*  "R from"  
Move the topmost item on the Return Stack back to the Data Stack.

<a id="r-fetch">`r@` *( -- n ) ( R: n -- n )*  "R fetch"  
*Copy* the topmost Return Stack item, leaving the Return Stack unmodified.

<a id="rdrop">`rdrop` *( R: n -- )*  "R drop"  
Discard the topmost Return Stack item.

<a id="2to-r">`2>r` *( a1 a2 -- ) ( R: -- a1 a2 )*  "two to R"  
`2r>` *( -- a1 a2 ) ( R: a1 a2 -- )*  "two R from"  
`2r@` *( -- a1 a2 ) ( R: a1 a2 -- a1 a2 )*  "two R fetch"  
`2rdrop` *( R: a1 a2 -- )*  "two R drop"  
Move double-cell numbers to and from the Return Stack.

<a id="rsecond">`rsecond` *( -- n1 ) ( R: n1 n2 -- n1 n2 )*  "R second"  
Copy the second-to-top Return Stack item to the Data Stack.

<a id="rthird">`rthird` *( -- n1 ) ( R: n1 n2 n3 -- n1 n2 n3)*  "R third"  
Copy the thirdmost Return Stack item to the Data Stack.

[↑ Contents ↑](#contents)  

# Comments

<a id="paren-comment">`(` *( -- )*  "paren"  
Begin a *block comment* that is terminated with a `)`.  Everything between `(` and `)` is ignored by compiler.  The `(` *must* have one or more whitespace characters immediatly following it.  If it is not followed by whitespace, as in `(emit)` for instance, then the `(` is understood to be part of a name and not a comment.

<a id="backslash-comment">`\` *( -- )*  "backslash"  
Begin a *line comment*.  The compiler discards everything between `\` and the end of the line.  Like `(`, the `\` must be immediately followed by whitespace in order to be a comment.

[↑ Contents ↑](#contents)  

# Arithmetic Operators

<a id="plus-op">`+` *( n1 n2 -- n' )*  "plus"  
Add the top two stack items together, leaving their sum on the stack.

<a id="minus-op">`-` *( n1 n2 -- n' )*  "minus"  
Subtract the top item from the second-to-top item (*n'*=*n1*-*n2*).

<a id="negate">`negate` *( n -- n' )*  "negate"  
Perform arithmetic (two's complement) inversion on the top stack item.

<a id="d-plus">`d+` *( d1lo d1hi  d2lo  d2hi -- d'lo d'hi )*  "D plus"  
*Double-cell* addition: add two double-cell (64-bit) numbers and return the double-cell result.

<a id="d-minus">`d-` *( d1lo d1hi  d2lo  d2hi -- d'lo d'hi )*  "D minus"  
*Double-cell* subtraction: subtract *d2* from *d1* and return the double-cell result.

<a id="dnegate">`dnegate` *( dlo dhi -- d'lo d'hi )*  "D negate"  
*Double-cell* negation: *d'* is the arithmetic inverse of *d*.

<a id="m-plus">`m+` *( dlo dhi  n -- d'lo d'hi )*  "M plus"  
*Mixed* addition: add a *signed* number to a double-cell (64-bit) number.

<a id="um-plus">`um+` *( dlo dhi  u -- d'lo 'dhi )*  "U M plus"  
*Unsigned mixed* addition: add an unsigned number to a double-cell number.

<a id="under-plus">`under+` *( n1 n2 n3 -- n' n2 )*  "under plus"  
Add the top-of-stack to the thirdmost item, making the secondmost item the new top-of-stack.

<a id="under-minus">`under-` *( n1 n2 n3 -- n' n2 )*  "under minus"  
Subtract the top-of-stack from the thirdmost item, making the secondmost item the new top-of-stack.

<a id="star-op">`*` *( n1 n2 -- n' )*  "star"  
Multiply two single-cell (32-bit) numbers, producing a single-cell result.  Works on both signed and unsigned numbers.

<a id="m-star">`m*` *( n1 n2 -- dlo dhi )*  "M star"  
*Mixed* multiplication: multiply two signed single-cell numbers, producing a signed double-cell result.

<a id="um-star">`um*` *( u1 u2 -- udlo udhi )*  "U M star"  
*Unsigned mixed* muliplication: multiply two unsigned single-cell numbers, producing an unsigned double-cell result.

<a id="um-mod">`um/mod` *( udlo udhi u -- umod uquot )*  "U M slash mod"  
Perform 64/32-bit *unsigned* division.  Divide double-cell number *ud* by *u*, returning the quotient and modulus.

<a id="fm-mod">`fm/mod` *( dlo dhi n -- mod quot )*  "F M slash mod"  
Perform 64/32-bit *signed floored* division.  The quotient is always rounded toward negative infinity and the *modulus* takes the sign of the divisor.

<a id="sm-rem">`sm/rem` *( dlo dhi n -- rem quot )*  "S M slash rem"  
Perform 64/32-bit *signed symmetric* division.  The quotient is rounded toward zero and the *remainder* takes the sign of the dividend.

<a id="uslash">`u/` *( u1 u2 -- quot )*  "U slash"  
`/f` *( n1 n2 -- quot )*  "slash F"  
`/s` *( n1 n2 -- quot )*  "slash S"  
Perform 32-bit *unsigned, floored,* or *symmetric* division and return the quotient.

<a id="umod">`umod` *( u1 u2 -- umod )*  "U mod"  
`mod` *( n1 n2 -- mod )*  "mod"  
`rem` *( n1 n2 -- rem )*  "rem"  
Perform 32-bit *unsigned, floored,* or *symmetric* division and return the modulus/remainder.

<a id="uslashmod">`u/mod` *( u1 u2 -- umod uquot )*  "U slash mod"  
`/mod` *( n1 n2 -- mod quot )*  "slash mod"  
`/rem` *( n1 n2 -- rem quot )*  "slash rem"  
Perform 32-bit *unsigned, floored,* or *symmetric* division and return both the quotient and the modulus/remainder.

<a id="ustarslash">`u*/` *( u1 u2 u3 -- uquot )*  "U star slash"  
`*/f` *( n1 n2 n3 -- quot )*  "star slash F"  
`*/s` *( n1 n2 n3 -- quot )*  "star slash S"  
Multiply *u1/n1* by *u2/n2* producing a double-cell intermediate result, then divide it by *u3/n3* producing a single-cell final result.  These words allows fractions to be implemented with integers only, without risk of overflow.

<a id="ustarslashmod">`u*/mod` *( u1 u2 u3 -- umod uquot )*  "U star slash mod"  
`*/mod` *( n1 n2 n3 -- mod quot )*  "star slash mod"  
`*/rem` *( n1 n2 n3 -- rem quot )*  "star slash rem"  
Like `*/` but these also return the modulus/remainder of the division operation.

<a id="slash-op">`/` *( n1 n2 -- quot )*  "slash"  
`*/` *( n1 n2 n3 -- n' )*  "star slash"  
Depending on your Project Settings, these will either be aliases for `/s` and `*/s` (the default), or for `/f` and `*/f` if `FlooredDivision` is true.

<a id="s-to-d">`s>d` *( n -- dlo dhi )*  "S to D"  
Convert a signed *single*-cell number to a *double*-cell number.

<a id="d-to-s">`d>s` *( dlo dhi -- n )*  "D to S"  
Convert a *double*-cell number to a *single*-cell number.  Equivalent to `drop`.

<a id="one-plus">`1+` *( n -- n' )*  "one plus"  
`2+` *( n -- n' )*  "two plus"  
`4+` *( n -- n' )*  "four plus"  
`8+` *( n -- n' )*  "eight plus"  
`1-` *( n -- n' )*  "one minus"  
`2-` *( n -- n' )*  "two minus"  
`4-` *( n -- n' )*  "four minus"  
`8-` *( n -- n' )*  "eight minus"  
Increment or decrement by a small power of 2.  These are faster than `+` and `-`.

<a id="two-star">`2*` *( n -- n' )*  "two star"  
`4*` *( n -- n' )*  "four star"  
`8*` *( n -- n' )*  "eight star"  
`2/` *( n -- n' )*  "two slash"  
`4/` *( n -- n' )*  "four slash"  
`8/` *( n -- n' )*  "eight slash"  
Multiply or divide by a small power of 2.  These are faster than `lshift` and `rshift`.

<a id="d-one-plus">`d1+` *( dlo dhi -- d'lo d'hi )*  "D one plus"  
`d1-` *( dlo dhi -- d'lo d'hi )*  "D one minus"  
`d2*` *( dlo dhi -- d'lo d'hi )*  "D two star"  
`d2/` *( dlo dhi -- d'lo d'hi )*  "D two slash"  
Modify a double-cell number by a small amount.

<a id="log2">`log2` *( u -- u' )*  "log two"  
Return the *base-2* logarithm of an unsigned integer, truncated toward zero.

<a id="log10">`log10` *( u -- u' )*  "log ten"  
Return the *base-10* logarithm of an unsigned integer, truncated toward zero.

<a id="power2">`power2` *( u -- u' )*  "power two"  
Increase *u* to the nearest power-of-two.  If *u* is already a power-of-two then it is not changed.

<a id="root2">`root2` *( u -- u' )*  "root two"  
Compute the *integer square root* of *u*.  The unsigned result is truncated toward zero.

`sqrt` is a synonym for `root2`.

[↑ Contents ↑](#contents)  

# Bitwise Operators

<a id="and">`and` *( n1 n2 -- n' )*  "and"  
Logically "and" the arguments together and return the result.

<a id="or">`or` *( n1 n2 -- n' )*  "or"  
Perform an *inclusive* "or" operation.

<a id="xor">`xor` *( n1 n2 -- n' )*  "xor"  
Perform an *exclusive* "or" operation.

<a id="invert">`invert` *( n -- n' )*  "invert"  
Perform logical (one's complement) inversion.

<a id="rshift">`rshift` *( n u -- n' )*  "R shift"  
Logically shift *n* to the right by *u* bit positions.

<a id="lshift">`lshift` *( n u -- n' )*  "L shift"  
Logically shift *n* to the left by *u* bit positions.

<a id="arshift">`arshift` *( n u -- n' )*  "A R shift"  
*Arithmetically* shift *n* to the right, preserving the sign of *n*.

<a id="alshift">`alshift` *( n u -- n' )*  "A R shift"  
*Arithmetically* shift *n* to the left, preserving the sign of *n*.

<a id="dlshift">`dlshift` *( dlo dhi  u -- d'lo d'hi )*  "D L shift"  
Logically left shift the double-cell number *d* by *u* bit positions.

<a id="drshift">`drshift` *( dlo dhi  u -- d'lo d'hi )*  "D R shift"  
Logically right shift the double-cell number *d* by *u* bit positions.

<a id="lrotate">`lrotate` *( n u -- n' )*  "L rotate"  
Perform a 32-bit leftward rotation of *n* by *u* bit positions.

<a id="rrotate">`rrotate` *( n u -- n' )*  "R rotate"  
Perform a 32-bit rightward rotation of *n* by *u* bit positions.

<a id="hlrotate">`hlrotate` *( h u -- h' )*  "H L rotate"  
16-bit (*half*-cell) leftward rotation.

<a id="hrrotate">`hrrotate` *( h u -- h' )*  "H R rotate"  
16-bit (*half*-cell) rightward rotation.

<a id="clrotate">`clrotate` *( c u -- c' )*  "C L rotate"  
8-bit (*char*) leftward rotation.

<a id="crrotate">`crrotate` *( c u -- c' )*  "C R rotate"  
8-bit (*char*) rightward rotation.

<a id="mux">`mux` *( n1 n2 mask -- n' )*  "mux"  
*Multiplex* two numbers; logically "and" *n2* with *mask*, and *n1* with the inverse of *mask*, and "or" the results together.

<a id="demux">`demux` *( n mask -- n1 n2 )*  "demux"  
*De-multiplex* a number; *n2* is the logical "and" of *n* with *mask*, and *n1* is the "and" of *n* with the inverse of *mask*.

<a id="true">`true` *( -- flag )*  "true"  
Push a *true* flag onto the stack.  A true flag is a cell with all bits set.

<a id="false">`false` *( -- flag )*  "false"  
Push a *false* flag onto the stack.  A false flag has all bits cleared.

<a id="flag">`flag` *( n -- flag )*  "flag"  
Convert *n* to a *well-formed flag* (all bits either set or cleared).  If *n* is non-zero convert it to a *true* flag, otherwise *false*.

<a id="not">`not` *( n -- flag )*  "not"  
If *n* is zero then return *true*, otherwise *false*.

[↑ Contents ↑](#contents)  

# Comparators

<a id="zero-equal">`0=` *( n -- flag )*  "zero equal"  
Return *true* if *n* is zero, otherwise *false*.  Equivalent to `not`.

<a id="zero-not-equal">`0<>` *( n -- flag )*  "zero not equal"  
Return *true* if *n* is non-zero, otherwise *false*.  Equivalent to `flag`.

<a id="zero-less-than">`0<` *( n -- flag )*  "zero less"  
`0<=` *( n -- flag )*  "zero less or equal"  
`0>` *( n -- flag )*  "zero greater"  
`0>=` *( n -- flag )*  "zero greater or equal"  
Return *true* if *n* meets the specified condition, otherwise *false*.

<a id="d-zero-equal">`d0=` *( dlo dhi -- flag )*  "D zero equal"  
`d0<>` *( dlo dhi -- flag )*  "D zero not equal"  
`d0<` *( dlo dhi -- flag )*  "D zero less"  
`d0<=` *( dlo dhi -- flag )*  "D zero less or equal"  
`d0>` *( dlo dhi -- flag )*  "D zero greater"  
`d0>=` *( dlo dhi -- flag )*  "D zero greater or equal"  
Compare a double-cell number to zero.

<a id="equal-op">`=` *( n1 n2 -- flag )*  "equal"  
Return *true* if *n1* equals *n2*, otherwise *false.*

<a id="not-equal">`<>` *( n1 n2 -- flag )*  "not equal"  
Return *true* if *n1* does not equal *n2*, otherwise *false.*

<a id="less-than-op">`<` *( n1 n2 -- flag )*  "less"  
Return *true* if *n1* is less than *n2*, otherwise *false*, comparing *signed* numbers.

<a id="less-or-equal">`<=` *( n1 n2 -- flag )*  "less or equal"  
`>` *( n1 n2 -- flag )*  "greater"  
`>=` *( n1 n2 -- flag )*  "greater or equal"  
Perform a *signed* comparison of *n1* and *n2*.

<a id="u-less-than">`u<` *( u1 u2 -- flag )*  "U less or equal"  
`u<=` *( u1 u2 -- flag )*  "U less or equal"  
`u>` *( u1 u2 -- flag )*  "U greater"  
`u>=` *( u1 u2 -- flag )*  "U greater or equal"  
Perform an *unsigned* comparison of *u1* and *u2*.

<a id="d-equal">`d=` *( d1lo d1hi d2lo d2hi -- flag )*  "D equal"  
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

<a id="within">`within` *( n lo hi -- flag )*  "within"  
Return *true* if *lo<=n<hi*, otherwise *false*.

[↑ Contents ↑](#contents)  

# Flow Control

<a id="if">`if` *( n -- )*  
If *n* is non-zero, continue normal execution.  If *n* is zero, branch forward to a corresponding `else`, `then`, or `endif`.

<a id="else">`else` *( -- )*  
Branch forward to a corresponding `then` or `endif`.

<a id="then">`then` *( -- )*  
Resolve a forward branch and mark the end of a control structure.

<a id="endif">`endif` is a synonym for `then`  
Some programmers find `if..else..endif` to be more natural than `if..else..then`.

<a id="question-if">`?if` *( n -- n | )*  "question if"  
Perform a conditional forward branch, but leave *n* on the stack if it is non-zero.  Equivalent to `?dup if`.

<a id="exit">`exit` *( -- )*  
Terminate execution of the current word and return to the calling word.  The address to return to is at the top of the Return Stack.  Usually placed inside an `if..then` structure to perform a conditional exit.

<a id="ahead">`ahead` *( -- )*  
Branch forward to a corresponding `then`.  This word exists because it is compiled by `else`, but programmers rarely ever use it directly.

<a id="begin">`begin` *( -- )*  
Mark the origin of a `begin..again`, `begin..until`, or `begin..while..repeat` structure.

<a id="again">`again` *( -- )*  
Branch backward to the corresponding `begin`.  A `begin..again` structure is an infinite loop.

<a id="until">`until` *( n -- )*  
If *n* is non-zero, leave the control structure and continue normal execution.  If *n* is zero, branch backward to the corresponding `begin`.

<a id="while">`while` *( n -- )*  
If *n* is non-zero, continue normal execution.  If *n* is zero, branch forward to a corresponding `repeat` and leave the control structure.

<a id="repeat">`repeat` *( -- )*  
Branch backward to the corresponding `begin`, skipping past the intermediate `while`.

<a id="do">`do` *( limit index -- ) ( R: -- limit index )*  
Move the loop parameters *limit* and *index* to the Return Stack, and mark the origin of a `do..loop` structure.

<a id="loop">`loop` *( R: limit index -- limit index' |  )*  
Increment *index* by 1.  If *index* equals *limit*, drop the loop parameters from the Return Stack and continue normal execution.  If *index* hasn't reached *limit* yet, branch backward to the corresponding `do` or `?do`.

<a id="question-do">`?do` *( limit index -- ) ( R: --  | limit index )*  "question do"  
Check *index* against *limit*.  If they are equal, drop them both and branch forward to a corresponding `loop`, `+loop`, or `-loop`, skipping past the loop entirely.  Otherwise perform the function of `do`.  

<a id="plus-loop">`+loop` *( n -- ) ( R: limit index -- limit index' |  )*  "plus loop"  
`-loop` *( n -- ) ( R: limit index -- limit index' |  )*  "minus loop"  
Similar to `loop` except the step value *n* is added to or subtracted from *index* instead of incrementing *index* by 1.  `+loop` adds *n* to *index* and `-loop` subtracts *n* from *index*.  `+loop` terminates the loop when *index* crosses the boundary between *limit minus 1* and *limit*, and `-loop` terminates when *index* crosses the boundary between *limit plus 1* and *limit*.  The use of negative step values is permitted but not recommended because it tends to make the program difficult to follow.

<a id="i-op">`i` *( -- index ) ( R: limit index -- limit index )*  "I"  
`j` *( -- in2 ) ( R: lim2 in2 lim1 in1 -- lim2 in2 lim1 in1 )*  "J"  
`k` *( -- in3 ) ( R: lim3 in3 lim2 in2 lim1 in1 -- lim3 in3 lim2 in2 lim1 in1 )*  "K"  
Push the current *loop index* onto the Data Stack.  `i` returns the index of the current loop, or the innermost loop when used inside a nested `do..loop`.  `j` returns the index of the next `do..loop` outside the current one, and `k` the index of the thirdmost `do..loop`.  These words can only be used inside a `do..loop`.  `i` is equivalent to `r@` and `j` to `rthird`.

<a id="i-prime">`i'` *( -- limit ) ( R: limit index -- limit index )*  "I prime"  
Push the current *loop limit* onto the Data Stack.  `i'` should only be used inside a `do..loop`.  Equivalent to `rsecond`.

<a id="unloop">`unloop` *( R: limit index -- )*  
Discard the loop parameters from the Return Stack.  You must always remember to `unloop` before `exit`ing a word from inside a `do..loop`.  If you forget then the machine will interpret the *index* parameter as a return address and behave badly!

<a id="leave">`leave` *( -- ) ( R: limit index -- )*  
Discard the loop parameters and branch forward to a corresponding `loop`, `+loop`, or `-loop`, terminating the loop prematurely.  This is equivalent to factoring the `do..loop` into its own word definition and performing `unloop exit`.

<a id="culminate">`culminate` *( R: limit index -- limit index' )*  "culminate"  
`+culminate` *( R: limit index -- limit index' )*  "plus culminate"  
`-culminate` *( R: limit index -- limit index' )*  "minus culminate"  
`/culminate` *( R: limit index -- limit index' )*  "slash culminate"  
Similar to `leave` except these adjust the loop parameters so that the loop terminates at the end of the current iteration.  The current loop iteration continues and finishes normally.  Which version of `culminate` you should use depends on which type of `loop` you're in, and whether the step value is positive or negative.  Here are the guidelines:

- Use `culminate` with `loop`.  
- If the step value is *positive*, use `+culminate` with `+loop` and `-culminate` with `-loop`.  
- If the step value is *negative*, use `/culminate`.  

<a id="bounds">`bounds` *( addr u -- limit index )*  "bounds"  
Convert the memory range starting at address *addr* with length *u* bytes into a *limit* and *index* suitable as arguments to `do` or `?do`.  Equivalent to `over + swap`.

<a id="case">`case` *( value -- value )*  "case"  
Mark the beginning of a `case..endcase` structure.

<a id="of">`of` *( value test --  | value )*  "of"  
Compare *value* to *test*.  If they are equal, drop them both and continue execution.  If not equal, leave *value* on the stack and branch to a corresponding `endof`.

<a id="of-question">`of?` *( value condition --  | value )*  "of question"  
If *condition* is *true*, drop both arguments and continue execution.  If *false*, leave *value* on the stack and branch to a corresponding `endof`.

<a id="endof">`endof` *( -- )*  "end of"  
Branch to the corresponding `endcase`.

<a id="endcase">`endcase` *( value -- )*  "end case"  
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

<a id="catch">`catch` *( xt -- ior )*  "catch"  
Push a new *exception frame* onto the Exception Stack.  Execute *xt* and catch any exceptions thrown by *xt*.  If an exception occurs, restore the Data and Return stacks to the state they were in when *xt* was first executed, and return the Throw Code in *ior*.  If no exception is thrown, pop the exception frame and return zero in *ior*.

<a id="throw">`throw` *( ior -- )*  "throw"  
If *ior* is zero (indicating no error occurred), drop it and continue normal execution.  If *ior* is non-zero, pop an *exception frame* from the Exception Stack and continue execution at the `catch` that pushed the frame, passing *ior* as the Throw Code.  If the Exception Stack is empty (i.e. an "uncaught exception" occurs), then invoke `crash-system`, explained below. See the file *system/exceptions.fs* for a list of pre-defined Throw Codes.

<a id="crash-system">`crash-system` *( ior -- )*  "crash system"  
The behavior of `crash-system` depends on the *Debug* attribute in the *system.fs* file.  If *Debug* is *true* (meaning the program was compiled in Debug Mode), then initialize terminal output, display a stack trace and an error message corresponding to the value of *ior*, and lock the CPU.  If *Debug* is *false* (indicating a Release Mode build), then soft-reset the system.

<a id="bracket-if">`[if]` *( n -- )*  "bracket if"  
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

<a id="bracket-defined">`[defined]` *( "name" -- flag )*  "bracket defined"  
`[undefined]` *( "name" -- flag )*  "bracket undefined"  
Parse the next token from the input buffer and return a flag (true or false) indicating whether the token is a defined name or not.  The returned flag is typically passed as an argument to `[if]`.  These are executed immediately at compile time, and can be used in both interpretation and compilation states.

[↑ Contents ↑](#contents)  

# Memory Operations

<a id="fetch">`@` *( addr -- n )*  "fetch"  
`h@` *( addr -- h )*  "H fetch"  
`c@` *( addr -- c )*  "C fetch"  
`2@` *( addr -- dlo dhi )*  "two fetch"  
*Fetch* an item from memory address *addr*.  The fetched item becomes the new top-of-stack item, replacing the address.  Different versions exist for fetching 32-bit *cells* (`@`), 16-bit *half cells* (`h@`), 8-bit *chars* (`c@`), and 64-bit *double cells* (`2@`).

<a id="store">`!` *( n addr -- )*  "store"  
`h!` *( h addr -- )*  "H store"  
`c!` *( c addr -- )*  "C store"  
`2!` *( dlo dhi addr -- )*  "two store"  
*Store* a stack item into memory at the given address.  The number of bytes written to memory depends on which version of store is used.

<a id="s-fetch">`sh@` *( addr -- n )*  "S H fetch"  
`sc@` *( addr -- n )*  "S C fetch"  
Fetch a half cell or char and *sign extend* it to a full 32-bit cell.

<a id="plus-store">`+!` *( n addr -- )*  "plus store"  
`h+!` *( h addr -- )*  "H plus store"  
`c+!` *( c addr -- )*  "C plus store"  
`2+!` *( dlo dhi addr -- )*  "two plus store"  
*Add* a stack item to the number at the given memory address, and *store* the result at the address in memory.

<a id="on">`on` *( addr -- )*  "on"  
Set all bits of the cell at the given address to one.

<a id="off">`off` *( addr -- )*  "off"  
Clear all bits of the cell at the given address to zero.

<a id="move">`move` *( source destination u -- )*  "move"  
Perform a *block move* operation.  Copy *u* bytes from the region starting at *source* address to the region starting at *destination* address.  If the two regions overlap, `move` will ensure the data is copied correctly.

<a id="cmove">`cmove` *( source destination u -- )*  "C move"  
*Move characters* from *source* address to *destination* address.  `cmove` starts at low memory and works upward without checking for overlap, making it faster than `move` when copying small regions (less than 30 bytes or so).

<a id="cmove-up">`cmove>` *( source destination u -- )*  "C move up"  
*Move characters up* from *source* address to *destination* address.  `cmove>` starts at high memory and works downward, making it suitable for moving data upward in memory (i.e. when *destination* is greater than *source*).

<a id="fill">`fill` *( addr u c -- )*  "fill"  
Store the character *c* into every byte in the region starting at address *addr* with length *u* bytes.

<a id="erase">`erase` *( addr u -- )*  "erase"  
Fill the region described by *addr, u* with zeroes.

<a id="blank">`blank` *( addr u -- )*  "blank"  
Fill the region described by *addr, u* with spaces.

<a id="char-plus">`char+` and `byte+` are synonyms for `1+`.  
`char-` and `byte-` are synonyms for `1-`.  
`half+` and `half-` are synonyms for `2+` and `2-` respectively.  
`cell+` and `cell-` are synonyms for `4+` and `4-` respectively.  

<a id="halves">`halves` and `half/` are synonyms for `2*` and `2/` respectively.  
`cells` and `cell/` are synonyms for `4*` and `4/` respectively.  
`bytes`, `byte/`, `chars`, and `char/` are defined as null operations.  

<a id="byte">`byte` *( -- 1 )*  "byte"  
`half` *( -- 2 )*  "half"  
`cell` *( -- 4 )*  "cell"  
Push a literal 1, 2, or 4 onto the stack.  Note that the word `char` is NOT a synonym for `byte`, as it is already has a defined behavior.  See the *String Operators* section for the definition of `char`.

<a id="pad">`pad` *( -- addr )*  
Return the starting address of a region of *scratch memory*, which can be utilized for temporary data storage.  The `pad` region is always available; it does not need to be *allocated* and cannot be *freed*.

<a id="pad-size">`pad-size` *( -- u )*  
Return the size in bytes of the region returned by `pad`.  The default size is 64 bytes, and this can be changed in the *system/allocate.fs* file.  

<a id="allocate">`allocate` *( u -- addr ior )*  
Allocate *u* bytes from the *dynamic memory* pool.  *Addr* is the starting address of the allocated region, and *ior* is zero if the operation succeeded or a non-zero throw code on failure (i.e. if not enough dynamic memory is available).

<a id="free">`free` *( addr -- ior )*  
Return the region starting at *addr* to the *dynamic memory* pool.  *Addr* must have been obtained by a previous call to `allocate` or `resize`.  *Ior* is zero if the operation succeeded or a non-zero throw code on failure.  Note that if you `free` an address twice, or `free` an address that wasn't returned by `allocate` or `resize`, the memory pool will be corrupted and undefined behavior will result.

<a id="allocation">`allocation` *( addr -- u )*  
Return the size in bytes of the region starting at *addr*, which must have been obtained by a previous call to `allocate` or `resize`.  The returned size will always be equal to or greater than the argument previously passed to `allocate` or `resize`.

<a id="resize">`resize` *( addr1 u -- addr2 ior )*  
Change the size of the region starting at *addr1* to *u* bytes.  *Addr2* is the region's new starting address, and *ior* is zero if the operation succeeded or a non-zero throw code on failure.  *Addr1* must have been obtained by a previous call to `allocate` or `resize`.

<a id="available">`available` *( -- u )*  
Return the size in bytes of the remaining dynamic memory pool.  This number is decreased by `allocate` and increased by `free`.

<a id="init-memory">`init-memory` *( -- )*  
*Initialize* the dynamic memory pool.  This invalidates all addresses obtained by `allocate` or `resize`, and resets `available` to its maximum value.

[↑ Contents ↑](#contents)  

# Defining Words

A *Defining Word* is a word that creates new words.  Certain words in this section parse the next token from the input buffer and either create a new word with that token as its name, or they expect the parsed name to already be defined.  This is annotated with a *"name"* in the Defining Word's stack comment.

Unless otherwise noted, the words in this section must be used in *interpretation state* (i.e. outside of another word's definition), not in *compilation state* (i.e. inside a colon definition or assembly primitive).

<a id="create">`create` *( "name" -- )*  "create"  
*Create* a new word named *"name"* and place its code field in ROM at the current position of the ROMspace pointer.  When invoked, the new word pushes its ROM address onto the Data Stack, allowing software to access whatever data is at that position in ROM.  This region of data is called the *data field* of the Created Word.  The "type" of the data depends on how the Created Word is used by other parts of the program.  All other Defining Words implicitly invoke `create`.

*Example usage:*  
`create base-stats  25 ,  50 ,  40 ,  10 ,`

<a id="comma-op">`,` *( n -- )*  "comma"  
`h,` *( h -- )*  "H comma"  
`c,` *( c -- )*  "C comma"  
`2,` *( dlo dhi -- )*  "two comma"  
*Compile* the top-of-stack item into the *data field* in ROM of the most recent Created Word.  Different versions exist for compiling 32-bit *cells* (`,`), 16-bit *half cells* (`h,`), 8-bit *chars* (`c,`), and 64-bit *double cells* (`2,`).

<a id="zeroes">`zeroes,` *( u -- )*  "zeroes comma"  
Append *u* bytes, all with a value of zero, to the data field of the most recent Created Word.

<a id="chars-bracket">`chars[` *( "..]" -- )*  "chars bracket"  
`halves[` *( "..]" -- )*  "halves bracket"  
`cells[` *( "..]" -- )*  "cells bracket"  
Parse and compile a number from the input buffer, and repeat until a right bracket "]" token is encountered.  The compiler aborts with an error if a number is beyond the range of the specified data size, or if it encounters a token that isn't a valid number.

*Example usage:*  
`create base-stats  cells[ 25 50 40 10 ]`

`bytes[` is a synonym of `chars[`

<a id="constant">`constant` *( n "name" -- )*  "constant"  
Create a new *constant* and place *n* in the constant's data field.  When invoked, the new word pushes *n* onto the Data Stack.

*Example usage:*  
`7 constant max-speed`  
`... speed @ max-speed > if max-speed  speed ! endif ...`  

<a id="colon-op">`:` *( "name" -- )*  "colon"  
Create a new *colon definition* and switch the environment to *compilation state*.  Compile each subsequent word's address into the *data field* of the new colon definition (using `,`), until a `;` (semicolon) is encountered.  Once compiled, the new word can be invoked by other words like a "subroutine call."

*Example usage:*  
`: checkpoint ( n -- ) start-location !   rings @ 50 >= if bonus-stage endif ;`

<a id="semicolon-op">`;` *( -- )*  "semicolon"  
Finalize the currently-compiling colon definition, and switch the environment back to *interpretation state*.  `;` is a *compile-only word*, which means it can only occur in *compilation state*.

<a id="literal">`literal` *( n -- )*  "literal"  
Compile *n* into the current colon definition.  When executed, *n* will be pushed onto the stack. `literal` is a compile-only word.

<a id="two-literal">`2literal` *( dlo dhi -- )*  "two literal"  
Compile the double-cell number *d* into the current colon definition.  When executed, *d* will be pushed onto the stack. `2literal` is a compile-only word.

<a id="bracket-op">`[` *( -- )*  "bracket"  
Switch from *compilation* to *interpretation* state.  This is typically done to perform compile-time computations. `[` is a compile-only word.

*Example usage:*  
`: boosted-amount ( -- n ) [ stat  boost-amount  + ] literal ;`

<a id="right-bracket-op">`]` *( -- )*  "right bracket"  
Switch from *interpretation* to *compilation* state. `]` should only be used after `[` in a colon definition.

<a id="bracket-l">`]L` and `]2L` are shorthand for `] literal` and `] 2literal` respectively.

<a id="code">`code` *( "name" -- )*  "code"  
Create a new *assembly primitive* and make `Assembler` the active glossary.  The body of an assembly primitive is constructed using the built-in assembler instead of the Forth compiler, but otherwise a primitive is invoked by other words exactly like a colon definition.

*Example usage:*  
`code #object ( index -- addr ) 4 # tos lsl, objects # tos add, next`  

*See [exists in the future] for information on using the assembler.*

<a id="rawcode">`rawcode` *( "name" -- )*  "raw code"  
Create an new assembly subroutine.  The difference from `code` is that a `rawcode` does not have a *code field* pointer in the program ROM.  Therefore *"name"* cannot be invoked from a Forth colon definition, but only from another assembly routine using the CPU's jump or branch instructions.  A `rawcode` will typically end with the CPU's return-from-subroutine instruction, unlike `code` primitives which end with the assembler macro `next`.

<a id="noname">`:noname` *( -- xt )*  "colon no name"  
Begin a new colon definition and place the interpreter in *compilation* state.  Leave the *execution token* (*xt*) of the new definition on the stack.  The definition does not have a name, but can only be referenced via *xt*.  `:noname` can be used to place anonymous definitions in a vector table.

<a id="anon">`anon` *( -- xt )*  "anon"  
Begin a new assembly primitive and make `Assembler` the active glossary.  Leave the *execution token* (*xt*) of the new primitive on the stack.  `anon` is like `:noname` for assembly primitives.

<a id="buffer-colon">`buffer:` *( u "name" -- )*  "buffer colon"  
Create a new *RAM buffer*.  Place the current value of the RAMspace pointer into the buffer's *data field* and advance the pointer by *n* bytes.  When invoked, the buffer will push it's RAM address onto the stack for software to access, i.e. with `@` (fetch) or `!` (store).  The new buffer exists in *linear memory*, which is allotted at compile time and is different from *dynamic memory*, which is allocated at run time by `allocate`.  All Defining Words that allot space in RAM use linear memory and implicitly invoke `buffer:`.

<a id="variable">`variable` *( "name" -- )*  "variable"  
Create a new user variable.  A `variable` is a `buffer:` with one cell (4 bytes) allotted to it.

*Example usage:*  
`variable hitpoints`  
`: heal ( n -- ) hitpoints +! ;`  
`: damage ( n -- ) hitpoints @ swap - dup hitpoints ! 0< if die endif ;`  

<a id="value">`value` *( "name" -- )*  "value"  
Create a new user value.  A `value` is the same as a `variable`, except whereas a `variable` pushes its address when invoked, a `value` automatically fetches the number at its address and pushes that.  To assign a number to a `value`, use `to` as explained below.  Under certain circumstances a `value` might be more convenient than a `variable`.

*Example usage:*  
`value alive`  
`: die ( -- ) false to alive ;`  
`: mainloop ( -- ) begin alive while ... repeat ;`  

<a id="h-variable">`hvariable` *( "name" -- )*  "H variable"  
`cvariable` *( "name" -- )*  "C variable"  
`2variable` *( "name" -- )*  "two variable"  
`hvalue` *( "name" -- )*  "H value"  
`cvalue` *( "name" -- )*  "C value"  
`2value` *( "name" -- )*  "two value"  
Allot RAM buffers of various widths.

<a id="to">`to` *( x "name" -- )*  "to"  
Store *x* at the address associated with *"name"*, which must have been previously defined as a `value`.  The number of bytes written to memory corresponds to the type of `value` that was used to define *"name"*.  If *"name"* is a `2value` then *x* is a double-cell number.  `to` is a compile-only word.

<a id="plus-to">`+to` *( x "name" -- )*  "plus to"  
Similar to `to`, but this word *adds* its argument to the `value` associated with *"name"*.  `+to` is also a compile-only word.

<a id="defer">`defer` *( "name" -- )*  "defer"  
Create a Deferred Word.  Allot one cell (4 bytes) of RAM to hold an *execution token* ("xt") which is executed whenever *"name"* is invoked.  Deferred Words are Forth's equivalent to "function pointers."

<a id="is">`is` *( xt "name" -- )*  "is"  
Store the given *xt* (execution token) at the address associated with *"name"*, which must have been previously defined with `defer`.  When *"name"* is invoked it will execute *xt*.  `is` is a compile-only word.

*Example usage:*  
`defer cpu-player`  
`: easy-ai ( -- ) ... ;`  
`: hard-ai ( -- ) ... ;`  
`: set-difficulty ( flag -- ) if ['] hard-ai else ['] easy-ai endif is cpu-player ;`  

<a id="action-of">`action-of` *( "name" -- xt )*  "action of"  
Return the *xt* that *"name"* is set to execute.  *"name"* must be a Deferred Word.  `action-of` is a compile-only word.

<a id="defer-fetch">`defer@` *( xt1 -- xt2 )*  "defer fetch"  
Like `action-of`, but `defer@` takes its argument from the stack instead of parsing it from the input buffer.  *xt1* must be the execution token for a Deferred Word.  `defer@` is a compile-only word.

<a id="defer-store">`defer!` *( xt1 xt2 -- )*  "defer store"  
Store *xt1* into the Deferred Word represented by *xt2*.  `defer!` is a compile-only word.

<a id="tick-op">`'` *( "name" -- xt )*  "tick"  
Parse *"name"* from the input buffer and return its execution token *xt*.  `'` can only be used in interpretation state (i.e. outside of a colon definition).

<a id="bracket-tick">`[']` *( "name" -- xt )*  "bracket tick"  
Parse *"name"* from the input buffer and return its execution token *xt*.  `[']` is a compile-only word.  Use `[']` when compiling and `'` when interpreting.

<a id="to-body">`>body` *( xt -- addr )*  "to body"  
Return the *data field address* of *xt*.  `>body` is a state-smart word: it can be used in both interpretation and compilation states.

<a id="marker">`marker` *( "name" -- )*  "marker"  
Create a new *marker*.  When invoked, the `marker` erases all definitions from the compile-time environment that were defined after itself, including it's own definition.  Every word defined after the `marker` becomes unavailable once the marker is invoked.  Additionally, the *RAMspace* pointer is reset to the point it was at when the `marker` was defined (but the *ROMspace* pointer is unmodified).  The use of `marker` allows your program to consist of multiple, independent modules (i.e. title screen, overworld map, and level engine) that reuse the same linear RAM space, while also avoiding naming conflicts.

[↑ Contents ↑](#contents)  

# String Operators

Some of the words in this section display output in a terminal environment.  Any word that uses a terminal assumes the system is configured properly, as it is at initial start-up.  Once the background planes are repurposed as graphical displays the terminal words will have undefined behavior.  Words that don't access the terminal directly are always safe to use.

BlastForth does NOT use ASCII nor Unicode character codes.  It uses a custom character encoding scheme.

Unless otherwise noted, the words in this and all subsequent sections are *compile-only* words, and cannot be used in interpretation state.

<a id="emit">`emit` *( c -- )*  "emit"  
Display the 8-bit character *c* on the terminal and advance the cursor one unit to the right.

<a id="space">`space` *( -- )*  "space"  
Emit one space to the terminal.  Equivalent to `bl emit`.

<a id="spaces">`spaces` *( n -- )*  "spaces"  
If *n* is greater than zero, emit *n* spaces to the terminal.

<a id="type">`type` *( addr u -- )*  "type"  
Display the string described by *addr, u* on the terminal and advance the cursor accordingly.

<a id="cr">`cr` *( -- )*  "C R"  
Perform a *carriage return*.  Move the terminal cursor to the far left column and one row downward.

<a id="page">`page` *( -- )*  "page"  
Move the terminal cursor to the top left corner of the active plane and clear the plane to blank characters.

<a id="char">`char` *( "name" -- c )*  "char"  
Parse *"name"* from the input buffer and return the first character of *"name"*, discarding any subsequent characters.  `char` can only be used in *interpretation* state.

<a id="bracket-char">`[char]` *( "name" -- c )*  "bracket char"  
Parse *"name"* from the input buffer and return the first character of *"name"*, discarding any subsequent characters.  Use `[char]` when compiling and `char` when interpreting.

<a id="bl">`bl` *( -- c )*  "B L"  
Push the character code for a *blank* (i.e. space) onto the stack.  Because the text parser uses whitespace as the delimiter between tokens, this is the only way for software to get the blank character. `bl` is a state-smart word and can be used in both interpretation and compilation states.

<a id="s-quote">`s"` *( "text" -- addr u )*  "S quote"  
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

<a id="dot-quote">`."` *( "text" -- )*  "dot quote"  
Similar to `s"`, except `."` types the string on the terminal display instead of pushing it onto the stack.  `."` is the standard way to display a message to the user.

<a id="dot=paren">`.(` *( "text" -- )*  "dot paren"  
Parse *"text"*, delimited by a *right parenthesis* character, and display the string immediately, at compile time, on the host machine's terminal.  Nothing is compiled into the ROM file.  `.(` is the standard way to display a message to the *programmer*.

<a id="dot-flag">`.flag` *( flag -- )*  "dot flag"  
If *flag* is zero, type *"no"* to the terminal.  If *flag* is non-zero, type *"yes"*.

<a id="base">`base` *( -- addr )*  "base"  
Return the address of a cell containing the current number radix.  Words that type numbers to the terminal type them in the number base corresponding to `base`.

<a id="decimal">`decimal` *( -- )*  "decimal"  
Store 10 into `base`.  Numbers will now be displayed in base ten.

<a id="hex">`hex` *( -- )*  "hex"  
Store 16 into `base`.  Numbers will now be displayed in base sixteen.

<a id="dot-op">`.` *( n -- )*  "dot"  
Type the *signed* number *n* to the terminal, using the value in `base` as the number radix, followed by a space.

<a id="u-dot">`u.` *( u -- )*  "U dot"  
Type the *unsigned* number *u* to the terminal, using the value in `base` as the number radix, followed by a space.

<a id="d-dot">`d.` *( dlo dhi -- )*  "D dot"  
Type the *signed* double-cell number *d* to the terminal, using the value in `base` as the number radix, followed by a space.

<a id="ud-dot">`ud.` *( udlo udhi -- )*  "U D dot"  
Type the *unsigned* double-cell number *ud* to the terminal, using the value in `base` as the number radix, followed by a space.

<a id="dot-r">`.r` *( n align -- )*  "dot R"  
`u.r` *( u align -- )*  "U dot R"  
`d.r` *( dlo dhi align -- )*  "D dot R"  
`ud.r` *( udlo udhi align -- )*  "U D dot R"  
Type the given number to the terminal using *right alignment*.  The *align* parameter determines how wide of a column to display the number in.

<a id="hex-dot">`hex.` *( u -- )*  "hex dot"  
Type the number *u* in base sixteen, preceded by a "$" character, and ignore the value in `base`.

<a id="dhex-dot">`dhex.` *( udlo udhi -- )*  "hex dot"  
Type the double-cell number *ud* in base sixteen, preceded by a "$" character, and ignore the value in `base`.

<a id="string">`string` *( n -- addr u )*  "string"  
Convert the *signed* number *n* to a string using the *numeric string buffer*.  If the returned string is to be preserved then it should be moved (using `cmove`) to a permanent location as soon as possible.

<a id="ustring">`ustring` *( u -- addr u )*  "U string"  
Convert the *unsigned* number *u* to a string using the *numeric string buffer*.  If the returned string is to be preserved then it should be moved (using `cmove`) to a permanent location as soon as possible.

<a id="dstring">`dstring` *( dlo dhi -- addr u )*  "D string"  
Convert the *signed* double-cell number *d* to a string using the *numeric string buffer*.  If the returned string is to be preserved then it should be moved (using `cmove`) to a permanent location as soon as possible.

<a id="udstring">`udstring` *( udlo udhi -- addr u )*  "U D string"  
Convert the *unsigned* double-cell number *ud* to a string using the *numeric string buffer*.  If the returned string is to be preserved then it should be moved (using `cmove`) to a permanent location as soon as possible.

<a id="less-number">`<#` *( -- )*  "less number"  
Reset the *numeric string buffer* for a new number-to-string conversion.

<a id="less-double-number">`<##` is a synonym of `<#`.

<a id="hold">`hold` *( c -- )*  "hold"  
Append the character *c* to the beginning of the numeric string buffer.  `hold` must occur between `<#` and `#>`, or between `<##` and `##>`.

<a id="number-op">`#` *( u -- u' )*  "number"  
Divide *u* by the value in `base`, leaving the quotient on the stack, and appending the remainder's character code to the beginning of the numeric string buffer.  `#` must occur between `<#` and `#>`.  Note that `#` operates on *single-cell numbers*, which is different from a Standard Forth implementation where it operates on double-cell numbers.  For double-cell number conversion use `##` instead.

<a id="number-number">`##` *( udlo udhi -- ud'lo ud'hi )*  "double number"  
Divide the double-cell number *ud* by the value in `base`, leaving the double-cell quotient on the stack and appending the remainder's character code to the beginning of the numeric string buffer.  `##` must occur between `<##` and `##>`.

<a id="number-s">`#s` *( u -- 0 )*  "numbers"  
Perform the function of `#` at least once and repeat until *u* is zero.  `#s` must occur between `<#` and `#>`.

<a id="double-number-s">`##s` *( udlo udhi -- 0 0 )*  "double numbers"  
Perform the function of `##` at least once and repeat until *ud* is zero.  `##s` must occur between `<##` and `##>`.

<a id="sign">`sign` *( n -- )*  "sign"  
If *n* is less than zero, append a "-" (negative) character to the beginning of the numeric string buffer.  `sign` must occur between `<#` and `#>`, or between `<##` and `##>`.

<a id="number-greater">`#>` *( u -- addr' u' )*  "number greater"  
Drop *u* and return the address and length of the converted string, which resides within the *numeric string buffer*.

<a id="double-number-greater">`##>` *( udlo udhi -- addr' u' )*  "double number greater"  
Drop *ud* and return the address and length of the converted string, which resides within the *numeric string buffer*.

[↑ Contents ↑](#contents)  

# Alphanumeric Index

**Jump to:**
[**!**](#exclamation)
[**#**](#number)
[**$**](#dollar)
[**%**](#percent)
[**'**](#tick)
[**(**](#paren)
[**\***](#star)
[**+**](#plus)
[**-**](#minus)
[**,**](#comma)
[**.**](#dot)
[**/**](#slash)
[**0**](#zero)
[**1**](#one)
[**2**](#two)
[**4**](#four)
[**8**](#eight)
[**:**](#colon)
[**;**](#semicolon)
[**<**](#less-than)
[**=**](#equal)
[**>**](#greater-than)
[**?**](#question)
[**@**](#at)
[**\[**](#left-bracket)
[**\\**](#backslash)
[**\]**](#right-bracket)
[**{**](#left-curly)
[**}**](#right-curly)
[**~**](#tilde)  
[**A**](#a)
[**B**](#b)
[**C**](#c)
[**D**](#d)
[**E**](#e)
[**F**](#f)
[**G**](#g)
[**H**](#h)
[**I**](#i)
[**J**](#j)
[**K**](#k)
[**L**](#l)
[**M**](#m)
[**N**](#n)
[**O**](#o)
[**P**](#p)
[**Q**](#q)
[**R**](#r)
[**S**](#s)
[**T**](#t)
[**U**](#u)
[**V**](#v)
[**W**](#w)
[**X**](#x)
[**Y**](#y)
[**Z**](#z)

[↑ Contents ↑](#contents)  

<h2 id="exclamation">!</h2>  

[`!` *( n addr -- )*  "store"](#store)  Memory Operations  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="number">#</h2>  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="dollar">$</h2>  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="percent">%</h2>  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="tick">'</h2>  

[`'` *( "name" -- xt )*  "tick"](#tick-op)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="paren">(</h2>  

[`(` *( -- )*  "paren"](#paren-comment)  Comments  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="star">*</h2>  

[`*` *( n1 n2 -- n' )*  "star"](#star-op)  Arithmetic Operators  
[`*/` *( n1 n2 n3 -- quot )*  "star slash"](#slash-op)  Arithmetic Operators  
[`*/f` *( n1 n2 n3 -- quot )*  "slash F"](#ustarslash)  Arithmetic Operators  
[`*/mod` *( n1 n2 n3 -- mod quot )*  "star slash mod"](#ustarslashmod)  Arithmetic Operators  
[`*/rem` *( n1 n2 n3 -- rem quot )*  "star slash rem"](#ustarslashmod)  Arithmetic Operators  
[`*/s` *( n1 n2 n3 -- quot )*  "slash S"](#ustarslash)  Arithmetic Operators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="plus">+</h2>  

[`+` *( n1 n2 -- n' )*  "plus"](#plus-op)  Arithmetic Operators  
[`+!` *( n addr -- )*  "plus store"](#plus-store)  Memory Operations  
[`+culminate` *( R: limit index -- limit index' )*  "plus culminate"](#culminate)  Flow Control  
[`+loop` *( n -- ) ( R: limit index -- limit index' | )*  "plus loop"](#plus-loop)  Flow Control  
[`+to` *( x "name" -- )*  "plus to"](#plus-to)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="minus">-</h2>  

[`-` *( n1 n2 -- n' )*  "minus"](#minus-op)  Arithmetic Operators  
[`-2rot` *( a1 a2 b1 b2 c1 c2 -- c1 c2 a1 a2 b1 b2 )*  "minus two rote"](#2swap)  Data Stack Manipulators  
[`-culminate` *( R: limit index -- limit index' )*  "minus culminate"](#culminate)  Flow Control  
[`-loop` *( n -- ) ( R: limit index -- limit index' | )*  "minus loop"](#plus-loop)  Flow Control  
[`-rot` *( a b c -- c a b )*  "minus rote"](#minus-rot)  Data Stack Manipulators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="comma">,</h2>  

[`,` *( n -- )*  "comma"](#comma-op)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="dot">.</h2>  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="slash">/</h2>  

[`/` *( n1 n2 -- quot )*  "slash"](#slash-op)  Arithmetic Operators  
[`/culminate` *( R: limit index -- limit index' )*  "slash culminate"](#culminate)  Flow Control  
[`/f` *( n1 n2 -- quot )*  "slash F"](#uslash)  Arithmetic Operators  
[`/mod` *( n1 n2 -- mod quot )*  "slash mod"](#uslashmod)  Arithmetic Operators  
[`/rem` *( n1 n2 -- rem quot )*  "slash rem"](#uslashmod)  Arithmetic Operators  
[`/s` *( n1 n2 -- quot )*  "slash S"](#uslash)  Arithmetic Operators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="zero">0</h2>  

[`0<` *( n -- flag )*  "zero less than"](#zero-less-than)  Comparators  
[`0<=` *( n -- flag )*  "zero less or equal"](#zero-less-than)  Comparators  
[`0<>` *( n -- flag )*  "zero not equal"](#zero-not-equal)  Comparators  
[`0=` *( n -- flag )*  "zero equal"](#zero-equal)  Comparators  
[`0>` *( n -- flag )*  "zero greater"](#zero-less-than)  Comparators  
[`0>=` *( n -- flag )*  "zero greater or equal"](#zero-less-than)  Comparators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="one">1</h2>  

[`1+` *( n -- n' )*  "one plus"](#one-plus)  Arithmetic Operators  
[`1-` *( n -- n' )*  "one minus"](#one-plus)  Arithmetic Operators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="two">2</h2>  

[`2!` *( dlo dhi addr -- )*  "two store"](#store)  Memory Operations  
[`2*` *( dlo dhi -- d'lo d'hi )*  "two star"](#two-star)  Arithmetic Operators  
[`2+` *( dlo dhi -- d'lo d'hi )*  "two plus"](#one-plus)  Arithmetic Operators  
[`2+!` *( dlo dhi addr -- )*  "two plus store"](#plus-store)  Memory Operations  
[`2-` *( dlo dhi -- d'lo d'hi )*  "two minus"](#one-plus)  Arithmetic Operators  
[`2-rot` *( a1 a2 b1 b2 c1 c2 -- c1 c2 a1 a2 b1 b2 )*  "two minus rote"](#2swap)  Data Stack Manipulators  
[`2,` *( dlo dhi -- )*  "two comma"](#comma-op)  Defining Words  
[`2/` *( dlo dhi -- d'lo d'hi )*  "two slash"](#two-star)  Arithmetic Operators  
[`2>r` *( dlo dhi -- ) ( R: -- dlo dhi )*  "two to R"](#2to-r)  Return Stack Manipulators  
[`2@` *( addr -- dlo dhi )*  "two fetch"](#fetch)  Memory Operations  
[`2drop` *( a1 a2 -- )*  "two drop"](#2swap)  Data Stack Manipulators  
[`2dup` *( a1 a2 -- a1 a2 a1 a2 )*  "two doop"](#2swap)  Data Stack Manipulators  
[`2literal` *( dlo dhi -- )*  "two literal"](#two-literal)  Defining Words  
[`2nip` *( a1 a2 b1 b2 -- b1 b2 )*  "two nip"](#2swap)  Data Stack Manipulators  
[`2over` *( a1 a2 b1 b2 -- a1 a2 b1 b2 a1 a2 )*  "two over"](#2swap)  Data Stack Manipulators  
[`2r>` *( -- dlo dhi ) ( R: dlo dhi -- )*  "two R from"](#2to-r)  Return Stack Manipulators  
[`2r@` *( -- dlo dhi ) ( R: dlo dhi -- dlo dhi )*  "two R fetch"](#2to-r)  Return Stack Manipulators  
[`2rdrop` *( R: dlo dhi -- )*  "two R drop"](#2to-r)  Return Stack Manipulators  
[`2rot` *( a1 a2 b1 b2 c1 c2 -- b1 b2 c1 c2 a1 a2 )*  "two rote"](#2swap)  Data Stack Manipulators  
[`2swap` *( a1 a2 b1 b2 -- b1 b2 a1 a2 )*  "two swap"](#2swap)  Data Stack Manipulators  
[`2tuck` *( a1 a2 b1 b2 -- b1 b2 a1 a2 b1 b2 )*  "two tuck"](#2swap)  Data Stack Manipulators  
[`2value` *( "name" -- )*  "two value"](#h-variable)  Defining Words  
[`2variable` *( "name" -- )*  "two variable"](#h-variable)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="four">4</h2>  

[`4*` *( n -- n' )*  "four star"](#two-star)  Arithmetic Operators  
[`4+` *( n -- n' )*  "four plus"](#one-plus)  Arithmetic Operators  
[`4-` *( n -- n' )*  "four minus](#one-plus)  Arithmetic Operators  
[`4/` *( n -- n' )*  "four slash"](#two-star)  Arithmetic Operators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="eight">8</h2>  

[`8*` *( n -- n' )*  "eight star"](#two-star)  Arithmetic Operators  
[`8+` *( n -- n' )*  "eight plus"](#one-plus)  Arithmetic Operators  
[`8-` *( n -- n' )*  "eight minus"](#one-plus)  Arithmetic Operators  
[`8/` *( n -- n' )*  "eight slash"](#two-star)  Arithmetic Operators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="colon">:</h2>  

[`:` *( "name" -- )*  "colon"](#colon-op)  Defining Words  
[`:noname` *( -- xt )*  "colon no name"](#noname)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="semicolon">;</h2>  

[`;` *( -- )*  "semicolon"](#semicolon-op)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="less-than"><</h2>  

[`<` *( n1 n2 -- flag )*  "less than"](#less-than-op)  Comparators  
[`<=` *( n1 n2 -- flag )*  "less or equal"](#less-or-equal)  Comparators  
[`<>` *( n1 n2 -- flag )*  "not equal"](#not-equal)  Comparators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="equal">=</h2>  

[`=` *( n1 n2 -- flag )*  "equal"](#equal-op)  Comparators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="greater-than">></h2>  

[`>` *( n1 n2 -- flag )*  "greater than"](#less-or-equal)  Comparators  
[`>=` *( n1 n2 -- flag )*  "greater or equal"](#less-or-equal)  Comparators  
[`>body` *( xt -- addr )*  "to body"](#to-body)  Defining Words  
[`>r` *( n -- ) ( R: -- n )*  "to R"](#to-r)  Return Stack Manipulators  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="question">?</h2>  

[`?do` *( limit index -- ) ( R: -- limit index | )*  "question do"](#question-do)  Flow Control  
[`?dup` *( n --  | n n )*  "question doop"](#question-dup)  Data Stack Manipulators  
[`?if` *( n -- n | )*  "question if"](#question-if)  Flow Control  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="at">@</h2>  

[`@` *( addr -- n )*  "fetch"](#fetch)  Memory Operations  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="left-bracket">[</h2>  

[`[` *( -- )*  "bracket"](#bracket-op)  Defining Words  
[`[']` *( "name" -- xt )*  "bracket tick"](#bracket-tick)  Defining Words  
[`[defined]` *( "name" -- flag )*  "bracket defined"](#bracket-defined)  Flow Control  
[`[else]` *( -- )*  "bracket else"](#bracket-if)  Flow Control  
[`[endif]` *( -- )*  "bracket end if"](#bracket-if)  Flow Control  
[`[if]` *( n -- )*  "bracket if"](#bracket-if)  Flow Control  
[`[then]` *( -- )*  "bracket then"](#bracket-if)  Flow Control  
[`[undefined]` *( "name" -- flag )*  "bracket undefined"](#bracket-defined)  Flow Control  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="backslash">\</h2>  

[`\` *( -- )*  "backslash"](#backslash-comment)  Comments  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="right-bracket">]</h2>  

[`]` *( -- )*  "right bracket"](#right-bracket-op)  Defining Words  
[`]2L` *( dlo dhi -- )*  "right bracket two L"](#bracket-l)  Defining Words  
[`]L` *( n -- )*  "right bracket L"](#bracket-l)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="left-curly">{</h2>  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="right-curly">}</h2>  

[↑ Index ↑](#alphanumeric-index)  

<h2 id="tilde">~</h2>  

[↑ Index ↑](#alphanumeric-index)  

## A

[`action-of` *( "name" -- xt )*  "action of"](#action-of)  Defining Words  
[`again` *( -- )*  "again"](#again)  Flow Control  
[`ahead` *( -- )*  "ahead"](#ahead)  Flow Control  
[`allocate` *( u -- addr ior )*  "allocate"](#allocate)  Memory Operations  
[`allocation` *( addr -- u )*  "allocation"](#allocation)  Memory Operations  
[`alshift` *( n1 n2 -- n' )*  "A L shift"](#alshift)  Bitwise Operators  
[`and` *( n1 n2 -- n' )*  "and"](#and)  Bitwise Operators  
[`anon` *( -- xt )*  "anon"](#anon)  Defining Words  
[`arshift` *( n1 n2 -- n' )*  "A R shift"](#arshift)  Bitwise Operators  
[`available` *( -- u )*  "available"](#available)  Memory Operations  

[↑ Index ↑](#alphanumeric-index)  

## B

[`begin` *( n -- )*  "begin"](#begin)  Flow Control  
[`blank` *( addr u -- )*  "blank"](#blank)  Memory Operations  
[`bounds` *( addr u -- limit index' )*  "bounds"](#bounds)  Flow Control  
[`buffer:` *( n "name" -- )*  "buffer colon"](#buffer-colon)  Defining Words  
[`byte` *( -- n )*  "byte"](#byte)  Memory Operations  
[`byte+` *( n -- n' )*  "byte plus"](#char-plus)  Memory Operations  
[`byte-` *( n -- n' )*  "byte minus"](#char-plus)  Memory Operations  
[`byte/` *( n -- n' )*  "byte slash"](#halves)  Memory Operations  
[`bytes` *( n -- n' )*  "bytes"](#halves)  Memory Operations  
[`bytes[` *( ... \] -- )*  "bytes bracket"](#chars-bracket)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

## C

[`c!` *( c addr -- )*  "C store"](#store)  Memory Operations  
[`c+!` *( c addr -- )*  "C plus store"](#plus-store)  Memory Operations  
[`c,` *( c -- )*  "C comma"](#comma-op)  Defining Words  
[`c@` *( addr -- c )*  "C fetch"](#fetch)  Memory Operations  
[`case` *( value -- value )*  "case"](#case)  Flow Control  
[`catch` *( xt -- ior)*  "catch"](#catch)  Flow Control  
[`cell` *( -- n )*  "cell"](#byte)  Memory Operations  
[`cell+` *( n -- n' )*  "cell plus"](#char-plus)  Memory Operations  
[`cell-` *( n -- n' )*  "cell minus"](#char-plus)  Memory Operations  
[`cell/` *( n -- n' )*  "cell slash"](#halves)  Memory Operations  
[`cells` *( n -- n' )*  "cells"](#halves)  Memory Operations  
[`cells[` *( ... \] -- )*  "cells bracket"](#chars-bracket)  Defining Words  
[`char+` *( n -- n' )*  "char plus"](#char-plus)  Memory Operations  
[`char-` *( n -- n' )*  "char minus"](#char-plus)  Memory Operations  
[`char/` *( n -- n' )*  "char slash"](#halves)  Memory Operations  
[`chars` *( n -- n' )*  "chars"](#halves)  Memory Operations  
[`chars[` *( ... \] -- )*  "chars bracket"](#chars-bracket)  Defining Words  
[`clrotate` *( c u -- c' )*  "C L rotate"](#clrotate)  Bitwise Operators  
[`cmove` *( src dest length -- )*  "C move"](#cmove)  Memory Operations  
[`cmove>` *( src dest length -- )*  "C move up"](#cmove-up)  Memory Operations  
[`code` *( "name" -- )*  "code"](#code)  Defining Words  
[`constant` *( n "name" -- )*  "constant"](#constant)  Defining Words  
[`crash-system` *( ior -- )*  "crash system"](#crash-system)  Flow Control  
[`create` *( "name" -- )*  "create"](#create)  Defining Words  
[`crrotate` *( c u -- c' )*  "C R rotate"](#crrotate)  Bitwise Operators  
[`culminate` *( R: limit index -- limit index' )*  "culminate"](#culminate)  Flow Control  
[`cvalue` *( "name" -- )*  "C value"](#h-variable)  Defining Words  
[`cvariable` *( "name" -- )*  "C variable"](#h-variable)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

## D

[`d+` *( d1lo d1hi d2lo d2hi -- d'lo d'hi )*  "D plus"](#d-plus)  Arithmetic Operators  
[`d-` *( d1lo d1hi d2lo d2hi -- d'lo d'hi )*  "D minus"](#d-minus)  Arithmetic Operators  
[`d0<` *( dlo dhi -- flag )*  "D zero less"](#d-zero-equal)  Comparators  
[`d0<=` *( dlo dhi -- flag )*  "D zero less or equal"](#d-zero-equal)  Comparators  
[`d0<>` *( dlo dhi -- flag )*  "D zero not equal"](#d-zero-equal)  Comparators  
[`d0=` *( dlo dhi -- flag )*  "D zero equal"](#d-zero-equal)  Comparators  
[`d0>` *( dlo dhi -- flag )*  "D zero greater"](#d-zero-equal)  Comparators  
[`d0>=` *( dlo dhi -- flag )*  "D zero greater or equal"](#d-zero-equal)  Comparators  
[`d1+` *( d1lo d1hi -- d'lo d'hi )*  "D one plus"](#d-one-plus)  Arithmetic Operators  
[`d1-` *( d1lo d1hi -- d'lo d'hi )*  "D one minus"](#d-one-plus)  Arithmetic Operators  
[`d2*` *( d1lo d1hi -- d'lo d'hi )*  "D two star"](#d-one-plus)  Arithmetic Operators  
[`d2/` *( d1lo d1hi -- d'lo d'hi )*  "D two slash"](#d-one-plus)  Arithmetic Operators  
[`d<` *( d1lo d1hi d2lo d2hi -- flag )*  "D less"](#d-equal)  Comparators  
[`d<=` *( d1lo d1hi d2lo d2hi -- flag )*  "D less or equal"](#d-equal)  Comparators  
[`d<>` *( d1lo d1hi d2lo d2hi -- flag )*  "D not equal"](#d-equal)  Comparators  
[`d=` *( d1lo d1hi d2lo d2hi -- flag )*  "D equal"](#d-equal)  Comparators  
[`d>` *( d1lo d1hi d2lo d2hi -- flag )*  "D greater"](#d-equal)  Comparators  
[`d>=` *( d1lo d1hi d2lo d2hi -- flag )*  "D greater or equal"](#d-equal)  Comparators  
[`d>s` *( dlo dhi -- n )*  "D to S"](#d-to-s)  Arithmetic Operators  
[`defer` *( "name" -- )*  "defer"](#defer)  Defining Words  
[`defer!` *( xt1 xt2 -- )*  "defer store"](#defer-store)  Defining Words  
[`defer@` *( xt1 -- xt2 )*  "defer fetch"](#defer-fetch)  Defining Words  
[`demux` *( n mask -- n1 n2 )*  "demux"](#demux)  Bitwise Operators  
[`dlshift` *( udlo udhi u -- ud'lo ud'hi )*  "D L shift"](#dlshift)  Bitwise Operators  
[`dnegate` *( dlo dhi -- d'lo d'hi )*  "D negate"](#dnegate)  Arithmetic Operators  
[`do` *( limit index -- ) ( R: -- limit index )*  "do"](#do)  Flow Control  
[`drop` *( a -- )*  "drop"](#drop)  Data Stack Manipulators  
[`drshift` *( udlo udhi u -- ud'lo ud'hi )*  "D R shift"](#drshift)  Bitwise Operators  
[`dup` *( a -- a a )*  "doop"](#dup)  Data Stack Manipulators  

[↑ Index ↑](#alphanumeric-index)  

## E

[`else` *( -- )*  "else"](#else)  Flow Control  
[`endcase` *( value -- )*  "end case"](#endcase)  Flow Control  
[`endif` *( -- )*  "end if"](#endif)  Flow Control  
[`endof` *( -- )*  "end of"](#endof)  Flow Control  
[`erase` *( addr u -- )*  "erase"](#erase)  Memory Operations  
[`exit` *( -- )*  "exit"](#exit)  Flow Control  

[↑ Index ↑](#alphanumeric-index)  

## F

[`false` *( -- flag )*  "false"](#false)  Bitwise Operators  
[`fill` *( addr u c -- )*  "fill"](#fill)  Memory Operations  
[`flag` *( n -- flag )*  "flag"](#flag)  Bitwise Operators  
[`fm/mod` *( dlo dhi n -- mod quot )*  "F M slash mod"](#fm-mod)  Arithmetic Operators  
[`fourth` *( a b c d -- a b c d a )*  "fourth"](#fourth)  Data Stack Manipulators  
[`free` *( addr -- ior )*  "free"](#free)  Memory Operations  

[↑ Index ↑](#alphanumeric-index)  

## G

[↑ Index ↑](#alphanumeric-index)  

## H

[`h!` *( h addr -- )*  "H store"](#store)  Memory Operations  
[`h+!` *( h addr -- )*  "H plus store"](#plus-store)  Memory Operations  
[`h,` *( h -- )*  "H comma"](#comma-op)  Defining Words  
[`h@` *( addr -- h )*  "H fetch"](#fetch)  Memory Operations  
[`half` *( -- n )*  "half"](#byte)  Memory Operations  
[`half+` *( n -- n' )*  "half plus"](#char-plus)  Memory Operations  
[`half-` *( n -- n' )*  "half minus"](#char-plus)  Memory Operations  
[`half/` *( n -- n' )*  "half slash"](#halves)  Memory Operations  
[`halves` *( n -- n' )*  "halves"](#halves)  Memory Operations  
[`halves[` *( ... \] -- )*  "halves bracket"](#chars-bracket)  Defining Words  
[`hlrotate` *( h u -- h' )*  "H L rotate"](#hlrotate)  Bitwise Operators  
[`hrrotate` *( h u -- h' )*  "H R rotate"](#hrrotate)  Bitwise Operators  
[`hvalue` *( "name" -- )*  "H value"](#h-variable)  Defining Words  
[`hvariable` *( "name" -- )*  "H variable"](#h-variable)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

## I

[`i` *( -- index ) ( R: limit index -- limit index )*  "I"](#i-op)  Flow Control  
[`i'` *( -- limit ) ( R: limit index -- limit index )*  "I prime"](#i-prime)  Flow Control  
[`if` *( n -- )*  "if"](#if)  Flow Control  
[`init-memory` *( -- )*  "init memory"](#init-memory)  Memory Operations  
[`invert` *( n -- n' )*  "invert"](#invert)  Bitwise Operators  
[`is` *( xt "name" -- )*  "is"](#is)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

## J

[`j` *( -- in2 ) ( R: lim2 in2 lim1 in1 -- lim2 in2 lim1 in1 )*  "J"](#i-op)  Flow Control  
[↑ Index ↑](#alphanumeric-index)  

## K

[`k` *( -- in3 ) ( R: lim3 in3 lim2 in2 lim1 in1 -- lim3 in3 lim2 in2 lim1 in1 )*  "K"](#i-op)  Flow Control  
[↑ Index ↑](#alphanumeric-index)  

## L

[`leave` *( R: limit index -- )*  "leave"](#leave)  Flow Control  
[`literal` *( n -- )*  "literal"](#literal)  Defining Words  
[`log2` *( u -- u' )*  "log two"](#log2)  Arithmetic Operators  
[`log10` *( u -- u' )*  "log ten"](#log10)  Arithmetic Operators  
[`loop` *( R: limit index -- limit index' | )*  "loop"](#loop)  Flow Control  
[`lrotate` *( u1 u2 -- u' )*  "L rotate"](#lrotate)  Bitwise Operators  
[`lshift` *( u1 u2 -- u' )*  "L shift"](#lshift)  Bitwise Operators  

[↑ Index ↑](#alphanumeric-index)  

## M

[`m*` *( n1 n2 -- d'lo d'hi )*  "M star"](#m-star)  Arithmetic Operators  
[`m+` *( dlo dhi n -- d'lo d'hi )*  "M plus"](#m-plus)  Arithmetic Operators  
[`marker` *( "name" -- )*  "marker"](#marker)  Defining Words  
[`mod` *( n1 n2 -- mod )*  "mod"](#umod)  Arithmetic Operators  
[`move` *( src dest length -- )*  "move"](#move)  Memory Operations  
[`mux` *( n1 n2 mask -- n' )*  "mux"](#mux)  Bitwise Operators  

[↑ Index ↑](#alphanumeric-index)  

## N

[`negate` *( n -- n' )*  "negate"](#negate)  Arithmetic Operators  
[`nip` *( a b -- b )*  "nip"](#nip)  Data Stack Manipulators  
[`not` *( n -- flag )*  "not"](#not)  Bitwise Operators  

[↑ Index ↑](#alphanumeric-index)  

## O

[`of` *( value test -- value | )*  "of"](#of)  Flow Control  
[`of?` *( value condition -- value | )*  "of question"](#of-question)  Flow Control  
[`off` *( addr -- )*  "off"](#off)  Memory Operations  
[`on` *( addr -- )*  "on"](#on)  Memory Operations  
[`or` *( n1 n2 -- n' )*  "or"](#or)  Bitwise Operators  
[`over` *( a b -- a b a )*  "over"](#over)  Data Stack Manipulators  

[↑ Index ↑](#alphanumeric-index)  

## P

[`pad` *( -- addr )*  "pad"](#pad)  Memory Operations  
[`pad-size` *( -- u )*  "pad size"](#pad-size)  Memory Operations  
[`pick` *( xn..x0 n -- xn..x0 xn )*  "pick"](#pick)  Data Stack Manipulators  
[`power2` *( u -- u' )*  "power two"](#power2)  Arithmetic Operators  

[↑ Index ↑](#alphanumeric-index)  

## Q

[↑ Index ↑](#alphanumeric-index)  

## R

[`r>` *( -- n ) ( R: -- )*  "R from"](#r-from)  Return Stack Manipulators  
[`r@` *( -- n ) ( R: -- n )*  "R fetch"](#r-fetch)  Return Stack Manipulators  
[`rawcode` *( "name" -- )*  "rawcode"](#rawcode)  Defining Words  
[`rdrop` *( R: -- n )*  "R drop"](#rdrop)  Return Stack Manipulators  
[`rem` *( n1 n2 -- rem )*  "rem"](#umod)  Arithmetic Operators  
[`repeat` *( -- )*  "repeat"](#repeat)  Flow Control  
[`resize` *( addr1 u -- addr2 ior )*  "resize"](#resize)  Memory Operations  
[`roll` *( xn..x0 n -- xn-1..x0 xn )*  "roll"](#roll)  Data Stack Manipulators  
[`root2` *( u -- u' )*  "root two"](#root2)  Arithmetic Operators  
[`rot` *( a b c -- b c a )*  "rote"](#rot)  Data Stack Manipulators  
[`rrotate` *( u1 u2 -- u' )*  "R rotate"](#rrotate)  Bitwise Operators  
[`rsecond` *( -- n1 ) ( R: n1 n2 -- n1 n2 )*  "R second"](#rsecond)  Return Stack Manipulators  
[`rshift` *( u1 u2 -- u' )*  "R shift"](#rshift)  Bitwise Operators  
[`rthird` *( -- n1 ) ( R: n1 n2 n3 -- n1 n2 n3 )*  "R third"](#rthird)  Return Stack Manipulators  

[↑ Index ↑](#alphanumeric-index)  

## S

[`s>d` *( n -- dlo dhi )*  "S to D"](#s-to-d)  Arithmetic Operators  
[`sc@` *( addr -- n )*  "S C fetch"](#s-fetch)  Memory Operations  
[`sh@` *( addr -- n )*  "S H fetch"](#s-fetch)  Memory Operations  
[`sm/rem` *( dlo dhi n -- rem quot )*  "S M slash rem"](#sm-rem)  Arithmetic Operators  
[`sqrt` *( u -- u' )*  "square root"](#root2)  Arithmetic Operators  
[`swap` *( a b -- b a )*  "swap"](#swap)  Data Stack Manipulators  

[↑ Index ↑](#alphanumeric-index)  

## T

[`then` *( -- )*  "then"](#then)  Flow Control  
[`third` *( a b c -- a b c a )*  "third"](#third)  Data Stack Manipulators  
[`throw` *( ior -- )*  "throw"](#throw)  Flow Control  
[`to` *( x "name" -- )*  "to"](#to)  Defining Words  
[`true` *( -- flag )*  "true"](#true)  Bitwise Operators  
[`tuck` *( a b -- b a b )*  "tuck"](#tuck)  Data Stack Manipulators  

[↑ Index ↑](#alphanumeric-index)  

## U

[`u*/` *( u1 u2 u3 -- uquot )*  "U star slash"](#ustarslash)  Arithmetic Operators  
[`u*/mod` *( u1 u2 u3 -- umod uquot )*  "U star slash mod](#ustarslashmod)  Arithmetic Operators  
[`u/` *( u1 u2 -- uquot )*  "U slash"](#uslash)  Arithmetic Operators  
[`u/mod` *( u1 u2 -- umod uquot )*  "U slash mod"](#uslashmod)  Arithmetic Operators  
[`u<` *( u1 u2 -- flag )*  "U less"](#u-less)  Comparators  
[`u<=` *( u1 u2 -- flag )*  "U less or equal"](#u-less)  Comparators  
[`u>` *( u1 u2 -- flag )*  "U greater"](#u-less)  Comparators  
[`u>=` *( u1 u2 -- flag )*  "U greater or equal"](#u-less)  Comparators  
[`ud<` *( ud1lo ud1hi ud2lo ud2hi -- flag )*  "U D less"](#d-equal)  Comparators  
[`ud<=` *( ud1lo ud1hi ud2lo ud2hi -- flag )*  "U D less or equal"](#d-equal)  Comparators  
[`ud>` *( ud1lo ud1hi ud2lo ud2hi -- flag )*  "U D greater"](#d-equal)  Comparators  
[`ud>=` *( ud1lo ud1hi ud2lo ud2hi -- flag )*  "U D greater or equal"](#d-equal)  Comparators  
[`um*` *( u1 u2 -- ud'lo ud'hi )*  "U M star"](#um-star)  Arithmetic Operators  
[`um+` *( dlo dhi u -- d'lo d'hi )*  "U M plus"](#um-plus)  Arithmetic Operators  
[`um/mod` *( udlo udhi u -- umod uquot )*  "U M slash mod"](#um-mod)  Arithmetic Operators  
[`umod` *( u1 u2 -- umod )*  "U mod"](#umod)  Arithmetic Operators  
[`under+` *( n1 n2 n3 -- n1' n2 )*  "under plus"](#under-plus)  Arithmetic Operators  
[`under-` *( n1 n2 n3 -- n1' n2 )*  "under minus"](#under-minus)  Arithmetic Operators  
[`unloop` *( R: limit index -- )*  "unloop"](#unloop)  Flow Control  
[`until` *( n -- )*  "until"](#until)  Flow Control  

[↑ Index ↑](#alphanumeric-index)  

## V

[`value` *( "name" -- )*  "value"](#value)  Defining Words  
[`variable` *( "name" -- )*  "variable"](#variable)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  

## W

[`while` *( n -- )*  "while"](#while)  Flow Control  
[`within` *( n lo hi -- flag )*  "within"](#within)  Comparators  

[↑ Index ↑](#alphanumeric-index)  

## X

[`xor` *( n1 n2 -- n' )*  "X or"](#xor)  Bitwise Operators  

[↑ Index ↑](#alphanumeric-index)  

## Y

[↑ Index ↑](#alphanumeric-index)  

## Z

[`zeroes,` *( u -- )*  "zeroes comma"](#zeroes)  Defining Words  

[↑ Index ↑](#alphanumeric-index)  





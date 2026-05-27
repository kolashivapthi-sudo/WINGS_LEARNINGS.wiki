Welcome to the WINGS_LEARNINGS wiki!
1. the **approach** followed by BOBROWS with LISP: _pattern matching & recurrsive transformation_.
2.has aldready pattern templates, identifies patterns.
3. AI handles longer operations by working outside in"like onion peel.
4.Later it reaches "base case"


1. later he talks how **LISP particularly suits to STUDENT** 
> prefix instead of infix
>Has LHS vs RHS >> lhs information it has >> rhs whats to be found out
> PROBLEM : how to handle , and . becoz these are used in lisp
>SOLUTION: adding backslash and |,| |.|
>lisp code output:<img width="517" height="428" alt="image" src="https://github.com/user-attachments/assets/67c08a4d-d711-4c30-9055-4108b465da90" />

HOW STUDENT DEIVIATES FROM ELIZA
>eliza isparroting the input we give 
> STUDENT varies from it doesnt only reads thems vut computes after it .

**WHAT HAPPENED **
> FIRST REMOVED PUNCTUATION TRAP 
> CLEANING THE NOISE
>SPLITTING THE SENTENCE AS CONDITIION AND QUESTION
>TURNING WORDS INTO MATH SYMBOLS

Filter: It strips out meaningless grammatical filler (noise words).

Translate: It converts the remaining phrases into raw algebraic formulas.

Flatten: It extracts nested formulas into a clean, flat list of equations.

Solve: It computes the math and prints the final answer.


**ALGORITHMIC TECHNIQUE**
>CONSTRAINT PROPAGATION : find the easiest equation , solve for one variable , plug that answer into all other equations, and repeat untill evrything is solved.

1. The Core Strategy: Loop, Plug, and Chug (solve)
game of elimination using a 5-step loop:
_Find an easy target_.
 It searches your equations to find one equation that has exactly one unknown variable.
If an equation has two unknowns , it skips it for now.
_Isolate it_: It rearranges that easy equation to get the unknown variable completely by itself on the left-hand side .
_Do the math:_
_Propagate _(The Domino Effect): It crosses that equation off its to-do list, takes that new piece of knowledge ($x = 8$), and substitutes the number 8 everywhere it sees an x in all the other remaining equations.
_Repeat:_ It calls itself recursively to do the exact same thing to the remaining, now easier, equations. 

he used "eval" in lisp which is built in function for solving maths

he says to print an output we need to use a trrifying string.

    ORIGINAL Program's Failure: It looks at the first non-noise words of each phrase independently. The first phrase gets assigned to a variable named daily. The second phrase gets assigned to a variable named cost. Because the names don't match exactly, the AI thinks they are two completely separate things, failing to solve the problem.

    Bobrow's Original Fix: Daniel Bobrow's original 1964 version used a multi-pass approach. First, it looked for exact matches. If the math solver got stuck, it loosened its restrictions and said: "Okay, let's assume any phrases that share words in common (like 'cost') are actually the exact same variable." ---

2. The Algorithmic Dead End: Missing Simultaneous EquationsI
Any high school algebra student can solve this using basic substitution because there are two linear equations and two unknowns. 
However, our version of STUDENT instantly fails here. 
Why? Because both equations contain two unknowns. the program completely gives up.

3. The Dangerous Math Bug: Division by Zero

Because STUDENT blindly manipulates symbols using rigid rules without understanding what the numbers actually mean, it falls into devastating mathematical traps when numbers equal zero.


_**TEST CASES**_
>>BASIC ENTITY SWAP
1."The daily cost of living for John is 50 dollars. The daily cost of living for Mary is 80 dollars. Find the total daily cost."

2."The price of a book is 20 dollars. If this price increases by 5 dollars, what is the new price?"

>>SILMULTANEOUS EQUATION BLINDNESS
 3.Fran's age plus twice Robin's age equals 30. Robin's age equals Fran's age minus 3. How old is Fran?"

>>DIVISION BY ZERO

4.Tom's speed divided by Sarah's speed equals 5. Sarah's speed is 0. What is Tom's speed?"







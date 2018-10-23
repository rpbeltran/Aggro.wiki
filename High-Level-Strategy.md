This document outlines the general process by which Aggro shall interpret Natural Language into runnable code.
The tone of this document is intended to be somewhat mysterious and dramatic, as if to beg the question of whether Aggro is really just an interpreter for Natural Language.. or if perhaps it is more a state of mind. It isn't though, just to be clear. It's just a program.

# The Six Stages of Aggro:
0. The reading of an input program
1. The identification of isolated propositions and queries
2. The making of an alias table
3. The grokking of stated rules
4. The generation of equivalent Prolog
5. The execution of aforementioned equivalent Prolog

## Stage 0) The reading of an input program

The reading in of an input program shall be implemented precisely as one might expect it to be. Programs may be specified by commandline input. Stateful environments sound like a good idea as well.

**Example:** `A year y is a leap year if 4 divides y evenly and 100 does not divide y or 400 divides y. Is 2012 a leap year?`

## Stage 1) The identification of isolated propositions and queries

**Example:**

    P0 :- y is a leap year
    P1 :- 4 divides y evenly
    P2 :- 100 does not divide y
    P3 :- 400 divides y

    Q0 :- 2012 is a leap year

## Stage 2) The making of an alias table

**Example:**
    "leap year" -> P0

## Stage 3) The grokking of stated rules

**Example:**
    (Rule 1)  P0 :- P1 and P2 or P3

## Stage 4) The generation of equivalent Prolog

### Step 4a) The generation of Prolog for Isolated propositions which do not apear in the LHS of rules

**Example:**

    p1( Arg_y ) :- divides( Arg_y, 4 ).
    p2( Arg_y ) :- not( divides( Arg_y, 100 ) ).
    p3( Arg_y ) :- divides( Arg_y, 400 ).

### Step 4b) The generation of Prolog for rules

**Example**

    p0( Arg_y ) :- p1( Arg_y ), p2( Arg_y ) ; p3( Arg_y ).

### Step 4c) The generation of Prolog for Queries

**Example**

    q0 :- p0( 2012 ).

## Stage 5) The execution of aforementioned equivalent Prolog

**Example**
    Yes



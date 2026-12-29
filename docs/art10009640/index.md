---
vid: '10009640'
title: Execution Time
authors:
- Alan Sykes
volume: '7'
issue: '4'
page: '25'
transcribed: from page images of VOL.7-NO.4-APRIL-1991.pdf, pages 27–32 (printed 25–30); Claude, 2026-12-29
review: draft
tags:
- education
- programming techniques
queries:
- 'Kept as printed: the example of ELSE (p.28) is typed with THEN, `R←''X←1 2 3'' THEN ''X←1 2 3 4''`; “Boolean reduction” for compression; the quotation marks around the result of `1/''THIS IS A STRING''`.'
status: transcribed
issue_tab: n4-april-1991
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 25](../7/4/VOL.7-NO.4-APRIL-1991.pdf#page=27)*
{ .transcribed }

by Alan Sykes
{ .byline }

The aim of this short note is to discuss the ‘execute’ function ⍎ and to present some important ways it can be used with great effect.

## What is ⍎?

Newcomers to programming sometimes have difficulty distinguishing between ‘string variables’ and ‘numeric variables’. For example in APL, the definitions

```apl
      A←'1 2 3'
      B←1 2 3
```

are quite distinct. To see this note that `⍴B` yields the answer `3` and `⍴A` `5`. This is because `A` has allocated to it five characters - `'1'`, `' '`, `'2'`, `' '`, `'3'`; in fact the APL expression `A←'1',' ','2',' ','3'` is equivalent. Further differences arise if we try to execute the commands

```apl
      1+B
 2 3 4


      1+A
 DOMAIN ERROR
 1+A
  ^
```

The statement with `A` can be rectified by ‘executing’ `A` first.

```apl
      1+⍎A
 2 3 4
```

showing that the string contents of A have been converted into their numeric equivalent.

The use of ⍎ however is more far reaching than this. Let’s take a slightly different example.

```apl
      A←'B←1 2 3 4'
```

The string contents of `A` now contain an executable APL statement. So not surprisingly when `A` is executed, the statement in quotes is processed by the APL interpreter.

```apl
      B
 1 2 3
      ⍎A
      B
 1 2 3 4
```

At the very least this provides one with a mechanism for repeatedly executing a complicated APL statement without having to write an APL program - possibly an attractive proposition for teachers who would like their students to use programs as soon as possible but cannot afford the time to show them how to write programs in APL. (Of course direct definition is a much better approach in this situation.)

However there are a number of ways in which execute can be exploited with great effect, particularly in the area of making choices within a program. The following sections demonstrate some ideas on this topic.

Incidentally, if we wish to allocate a string variable to `B` in the above example, then we must use a repeated quote:

```apl
      A←'B←''1 2 3 4'''
      A
 B←'1 2 3 4'
```

## Choices

Suppose in a program, you have a variable `C` which can take the values `1,2`. Also suppose that if `C=1`, you wish to perform `TASK1`, whilst if `C=2`, you wish to perform `TASK2`. If `TASK1` and `TASK2` both require a right argument `X` say, then instead of branching on condition `C`, ⍎ may be used in the form:

```apl
      ⍎'TASK',(⍕C),' X'
```

This works because if `C=1`, then `⍕C` (format `C`) becomes the character ‘1’ and so the argument of ⍎ is the string `'TASK1 X'`. (Note the space to the left of ‘`X`’ is crucial.)

A second possibility for choice in programming makes use of the fact that

```apl
      1/'THIS IS A STRING'
 'THIS IS A STRING'
```

whereas

```apl
      0/'THIS IS A STRING'

```

What is happening here is that the Boolean reduction (`0 1 1/'CAT'` giving the string `'AT'`) is being used with a scalar argument (`1` or `0`) which is then effectively replicated to the same size as the string - hence `1/`.... gives the whole string, whilst `0/`.... gives the null string.

Hence an alternative version of the previous choice of `TASK1` and `TASK2` can be written

```apl
      ⍎(C=1)/'TASK1 X'
      ⍎(C=2)/'TASK2 X'
```

This use of ⍎ is particularly useful in programming, conditionally to execute a statement or pass through to the next line, without the need to branch.

## IF ... THEN ... ELSE

This is a familiar construct in many programming languages, but not in APL. But if you want it, because you feel it helps you to read your programs, then you can have it, at the expense of writing three small programs. The idea is to construct `IF`, `THEN`, `ELSE` so that we could write an APL statement such as

```apl
      IF 'C=1' THEN 'TASK1 X' ELSE 'TASK2 X'
```

First the program `ELSE` which is designed to combine the two executable statements into a two-row character matrix.

```apl
     ∇ R←LA ELSE RA;M
[1]  ⍝ RA is string vector or scalar APL command
[2]  ⍝ LA is string vector or scalar APL command
[3]  ⍝ R is a two row matrix containing both commands
[4]   M←(⍴LA←,LA)⌈⍴RA←,RA
[5]   R←(2,M)⍴(M↑LA),M↑RA
     ∇


      R←'X←1 2 3' THEN 'X←1 2 3 4'
      R
 X←1 2 3
 X←1 2 3 4
      ⍴R
 2 9
```

Now `THEN` uses as its right argument the two-row matrix constructed by `ELSE`, and together with its left argument which when executed tells it which row to select, returns the command to be executed.

```apl
     ∇R←CONDITION THEN ACTIONMAT
[1]  R←ACTIONMAT[1+~⍎CONDITION;]
     ∇
```

And finally, a ‘syntactic sweetener’ `IF` which merely executes its right argument

```apl
     ∇IF STRING
[1]   ⍎STRING
     ∇
```

Hence piecing these together we can write, for example:

```apl
      C←1
      IF 'C=1' THEN 'X←1 2 3' ELSE 'X←1 2 3 4'
      X
 1 2 3
      C←2
      IF 'C=1' THEN 'X←1 2 3' ELSE 'X←1 2 3 4'
      X
 1 2 3 4
```

## A MENU Program

Finally in this article, we use ⍎ to construct a `MENU` program which activates a set of different functions by the careful selection of an appropriate key.

First we define the keys to be used; for example assume that there are four tasks denoted by the keys A,B,C,D.

```apl
      KEYS←'ABCD'
```

Secondly, we wish to explain on the screen what the options are that are selected by these keys. So we might use the `BOX` program of a previous issue to construct a matrix called `EXPLAIN`.

```apl
      EXPLAIN←BOX 'Option 1/Option 2/Option 3/Option 4/'
      EXPLAIN
 Option 1
 Option 2
 Option 3
 Option 4
```

Thirdly we list in matrix form the action programs that require execution. (Each line of `ACTION` could be a complicated APL expression which requires execution when selected.)

```apl
      ACTION←BOX 'ACTION1/ACTION2/ACTION3/ACTION4/MENU/'
```

Then a `MENU` program might look something like the following.

```apl
     ∇MENU
[1]   'Choose one of the following using only the keys ',KEYS
[2]   KEYS,'-',' ',EXPLAIN
[3]   ⍎,ACTION[KEYS⍳1↑⍞;]
     ∇
```

Some readers may not be familiar with the use of the ⍳ symbol in this way (usually referred to as the ‘dyadic iota’ construct). It is basically a vector look-up table function. For example

```apl
      3 1 2 4⍳1
 2
```

as the first occurrence of `1` in the left-hand side is in position `2`. Similarly

```apl
      'BACD'⍳'A'
 2
```

However, note what happens when there is no occurrence.

```apl
      'BACD'⍳'X'
 5
```

What is returned is `1` more than the length of the look-up table.

Hence in our application, `KEYS⍳1↑⍞` returns the value `1 2 3 4` according to the first key pressed equalling A,B,C,D and `5` if the first key pressed is not in `KEYS`. To cater for this case we have appended `MENU` to the end of the action list so that if an incorrect key is pressed, the menu is repeated.

(Note also the reason for the comma after the execute symbol. This is because the argument of ⍎ must be a string scalar or vector. As the code is written, `1↑⍞` returns a vector of length `1` and hence the indexing of `ACTION` uses a vector, hence a one line matrix is created.)

As you can see, this basic `MENU` program is very concise, and a good demonstration of the usefulness of the execute function.

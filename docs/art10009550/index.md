---
vid: '10009550'
title: More Fibbing
authors:
- Alan Sykes
volume: '3'
issue: '4'
page: '121'
transcribed: from page image of VOL.3-NO.4-APRIL-1987.pdf, page 123 (printed 121); Claude, 2026-12-29
review: draft
tags:
- programming techniques
- performance
queries:
- The index in FIB3 looks like `[,,1]` in the scan; read as `[;;1]`, the upper dots of the semicolons being lost, which gives the first 2N Fibonacci numbers as the text says.
status: transcribed
issue_tab: n4-april-1987
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 121](../3/4/VOL.3-NO.4-APRIL-1987.pdf#page=123)*
{ .transcribed }

by Dr Alan Sykes
{ .byline }

John Sullivan’s article (VECTOR Vol.3, No.1), raises some important issues concerning APL and its relationship with other languages. APL provides only rather inefficient tools (some more inefficient than others!) for solving those computational problems typified by the Fibonacci sequence. The most natural method is to consider looping (or function recursion) and the search for alternative methods, whilst intellectually stimulating, often give computer scientists (justified?) cause for concern! After all, John Sullivan’s solution (FIB2) isn’t recursive, nor does it involve only integer arithmetic.

However, to avoid such criticisms completely, it would be necessary to write our program in machine-code – undoubtedly the ‘best’ language for recursive integer arithmetic! Many computer scientists would not readily follow this course, and clearly some compromise between the efficiency of the program execution and the efficiency of the program construction is usually made. What we APLers must do is to show our readiness to construct auxiliary processors for those applications which demand them, thereby showing our computer science colleagues that we can “have our cake and eat it”.

In a wider context of computing solutions to difference (or differential) equations, John Sullivan has a point. Numerical solution of even simple difference equations can be fraught with the likelihood of numerical instability. Hence, if an exact solution is known, this may lead to an efficient and error-free method of computation. In this context, FIB2 is a good solution.

Incidentally, at the risk of invoking my own criticism, may I present an APL2 solution (which I hasten to add is much slower than FIB2). FIB3 calculates the first 2N Fibonacci numbers:

```apl
    ∇R←FIB3 N
[1] R←,(↑+.×\N⍴⊂2 2 ⍴ 1 1 1 2)[;;1]
    ∇
```

This example is interesting in the context of becoming familiar with useful ‘second-generation’ APL idioms. It is inefficient because the powers of the matrix

```
1  1
1  2
```

created by

```apl
+.×\N⍴⊂2 2⍴ 1 1 1 2
```

are not created recursively. The ‘scan’ operation ‘\\’ operates recursively with some binary operations; for example

```apl
+\⍳ 10000
```

is much faster than

```apl
-\⍳ 10000
```

because ‘+’ is ‘associative’ whereas ‘-’ is not. Although ‘+.×’ is an associative operation on matrices, the APL2 interpreter does not recognise this and hence the inefficiency.

I am very grateful to John Scholes of Dyadic Systems for his helpful comments on FIB3 during APL’86 at Manchester.

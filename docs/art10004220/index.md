---
vid: '10004220'
title: Thoughts on J←f g h
authors:
- Maurice Jordan
volume: '7'
issue: '4'
page: '119'
transcribed: from page images of VOL.7-NO.4-APRIL-1991.pdf, pages 121–127 (printed 119–125); Claude, 2026-12-29
review: draft
tags:
- language design
- programming techniques
queries:
- The author’s postal address (p.125) is omitted.
- 'Kept as printed: “this phrasal form?.” (p.119); the unmatched closing bracket after the last J expression (p.124).'
status: transcribed
issue_tab: n4-april-1991
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 119](../7/4/VOL.7-NO.4-APRIL-1991.pdf#page=121)*
{ .transcribed }

by Maurice Jordan
{ .byline }

## Introduction

These notes arise from ideas first stimulated by Iverson’s presentation at APL88 on yoke (which allows among other things infinite sets to be handled simply in APL), and function assignment e.g.

```apl
      sum←+/
```

Yoke has been superseded by the phrasal forms hook and fork (APL89) and these are now implemented in J (APL90). These phrasal forms assign meaning to phrases such as

```apl
      J←f g h
```

where f g and h are functions. Powerful though the concepts are, are they the best use of this phrasal form?.

## Experiments using Dyalog APL

Function assignment has been available in Dyalog APL since their introduction of defined operators in 1986. When used with operators it becomes possible to build quite complex functions in a simple sequence of assigned functions.

As soon as I got my hands on a Beta-release version of Dyalog/386, I began experimenting with fork and hook. Hook is simply expressed as an operator:

```apl
∇ Z←{A}(f hook g)B ⍝ Elidable left args must be enclosed in {}
 ⍝∇ Iverson/McDonnell's hook phrasal form.
 ⍝ Z←→A f g B (dyadic); B f g B (monadic)
  →(0≠⎕NC 'A')↓L1 ⋄ A←B
 L1:Z←A f g B
∇
```

But the trouble with fork is that it needs a mechanism for deriving an operator or a way of passing more than two functions to an operator. I quickly found that I could use Bob Smith’s NARS composition operator as implemented in Dyalog (analogous to & in J) to bind 3 functions so that they looked like one

```apl
      f∘g∘h
```

and thus fool the interpreter. Once inside the operator, the internal representation can be examined:

```apl
      fgh←+/∘÷∘⍴
      ∆DISP ⎕CR 'fgh' ⍝ ∆DISP is a utility to display nested
                      ⍝ structure
┌────────┬─┬─┐
│┌──┬─┬─┐│ │ │
││+/│∘│÷││∘│⍴│
│└──┴─┴─┘│ │ │
└────────┴─┴─┘
```

and in simple cases (where f g and h are primitive) the original f g and h can be reconstructed easily:

```apl
∇ Z←{A}(fns fork)B;f;g;h;FNS
 ⍝ Iverson/McDonnell's phrasal forms idea.
 ⍝      fns←→f∘g∘h; Z←({A} f B) g ({A} h B)
 ⍝ f g h are primitives here.
  FNS←⎕CR'fns'
  f←⍎⊃⊃FNS ⋄ g←⍎3⊃⊃FNS ⋄ h←⍎ 3⊃FNS ⍝ Monadic ⊃ is ↑ in APL2
  →(0=⎕NC'A')↑Monad ⋄ Z←(A f B)g A h B ⋄ →0
 Monad:Z←(f B)g h B
∇
```

This allows

```apl
      mean←+/∘÷∘⍴ fork
      mean 1 2 3 4 5
3
```

I was able to experiment enough with these operators to realise that their combination with function assignment leads to a powerful tool.

## A Better Way

This representation of fork depends on a fudge. The fudge is clumsy and difficult to generalise so that it deals with defined, derived-from-defined, and assigned functions. Instead of the composition primitive, relying on undocumented internals (therefore liable to change), why not regain control and use a defined operator?

```apl
∇ Z←(f j_ g)B
 ⍝∇ A Join operator to stack functions together for operator
 ⍝  calls and unstack them within the operator.
  →(B=0)↓L1 ⋄ Z←f ⋄ →0
 L1:Z←g
∇
```

This enables two (or more) functions to be joined together for syntactic binding in operator calls, and provides an easy means of unscrambling them again within the operator. This is used in the next generation of the fork operator:

```apl
∇ Z←{A}(fgh J_)B;fg;f;g;h
 ⍝∇ Performs J's fork construct when fgh is of form f j_ g j_ h
  ⍎(0=⎕NC 'A')/'A←right'
  fg←fgh 0 ⍝ fgh must be of form f j_ g j_ h
  f←fg 0
  g←fg 1
  h←fgh 1
  Z←(A f B)g(A h B)
 ⍝:⍺ MHJ 07Sep90
∇


      mean←+/ j_ ÷ j_ ⍴ J_
      mean 1 2 3 4 5
3
```

right is simply the right identity from Dictionary APL:

```apl
∇ B←{A}right B
 ⍝∇ Right identity (⊢ in Dictionary APL)
∇
```

as this is not a primitive in Dyalog APL. The idea of assigning an identity function for elided left arguments in ambivalent functions and operators comes from Phil Last. What a pity we can’t write

```apl
∇ Z←{A←⊢}(fgh J_) B
```

to supply a default for an elided left argument and avoid clumsy conditional executes or computed gotos.

## Even Simpler

A simpler construction, requiring only one call of `j_` results from

```apl
∇ Z←{A}(fg Fork h)B;f;g
 ⍝∇ A simpler form of fork depending on the 'stack' operator j_
  ⍎(0=⎕NC 'A')/'A←right'
  f←fg 0 ⍝ fg must be of form f j_ g
  g←fg 1
  Z←(A f B)g A h B
 ⍝:⍺ MHJ 07Sep90
∇


      mean←+/ j_ ÷ Fork ⍴
      mean 1 2 3 4 5
3
```

## Other Forms of Fork

Other forms of fork can be derived from

```apl
∇ Z←{A}(f strand g)B
  ⍎(0=⎕NC'A')/'A←right'
  Z←(A f B)(A g B)
∇


      mean←⊃∘(÷/)∘(+/ strand ⍴) ⍝ rather unlovely
```

or

```apl
      mean←⊃∘(÷/)∘(+/ j_ ⍴ fnarray)
```

where fnarray is an operator to simulate Benkard’s function array ideas but lacks the elegance to be shown here.

## Back to the Yoke

Although forks may be simulated in these ways their usage lacks the elegance achieved by simply, but tediously, building a series of defined operators to cover the `g` functions in the `f g h` fork (as in the original yoke idea) e.g.

```apl
∇ Z←{A}(f and g)B
 ⍝∇ AND operator for proposition functions f and g
  ⍎(0=⎕NC'A')/'A←right'
  Z←(A f B)∧A g B
∇


∇ Z←{A}(f or g)B
 ⍝∇ OR operator for proposition functions f and g
  ⍎(0=⎕NC'A')/'A←right'
  Z←(A f B)∨A g B
∇
```

so e.g.

```apl
      integer_matrix←integer and matrix
```

This approach has the advantage that with very little added complication an early exit and/or error handling may be provided, allowing `DOMAIN ERROR` to be avoided in functions such as

```apl
      probability←(≤∘1) and (≥∘0) and numeric
```

## Alternative Meaning for `f g h`

The experimentation with fork, hook and function assignment thus made possible confirm the expressive power of these constructs. However, much is due to the composition operator, this operator very soon starts to get in the way with simple functions such as matrix:

```apl
      matrix←⊃∘2∘=∘⍴∘⍴
```

which can be applied to any array:

```apl
      any_array←1∘left
```

APL allows me to assign from the right in a simple expression:

```apl
      Z←f g h A

      Z←f Y←g X←h A
```

When assigning functions, why can’t I write expressions such as

```apl
      Z←(fgh←f (gh←g h))A
```

In other words, why shouldn’t APL allow me to write

```apl
      matrix←⊃2=⍴⍴
      any_array←1⊣
```

In this context dyadic functions with left arguments are regarded as deriving monadic functions. Commute can be used for the rarer cases where we want a monadic function derived from a dyadic function and right argument e.g.

```apl
      spe←∊⍨ ⍝ 'spe'←⌽'eps'
```

For example, rewriting some J assignments from Vector 7.1 p 72 with APL equivalents:

```apl
cos=. 2o.            ⍝ cos←2○
g=. %&180            ⍝ g←÷∘180 ⍝ or g←180÷⍨
rfd=. o.g            ⍝ rfd←○g
cosd=. cos rfd       ⍝ cosd←cos rfd
sind=. 1o.o.(%&180)  ⍝ sind←1○○180÷⍨
```

This last expression was originally

```apl
sind=. 1&o.&(o.&(%&180))  ⍝ sind←1∘○∘(○∘(÷∘180)) ]
```

I have found that insertion of composition (and parentheses) into phrases for function assignment is often non-trivial. Yet, with the exception of cases like the definition of g above where an alternative is available through the commute operator, the expressions can be read simply if composition and parentheses are ignored. Why not provide the facility to write them without composition? Unfortunately this is in conflict with fork and hook. My experience so far is that fork and hook are a (not insignificant) minority of useful function assignments. For my purpose, it is more useful to use the yoke concept for fork, even if it means writing a family of operators which could have been derived from yoke.

## Conclusion

Although composition (`∘` in Dyalog and NARS, or & and other operators in J) is the basis for a lot of useful assigned functions and other constructions, it quickly ends up in the way. It should be possible to reduce it to an elided operator with a suitable definition of APL syntax. My impression is that there is a language of exceptional beauty simplicity and power struggling to emerge. Which constraint on our current thinking must be broken to release it?

## References and Further Reading

[1] Iverson *A Commentary on APL development* Presentation at APL88 published in QuoteQuad 19.1

[2] Iverson, McDonnell *Phrasal Forms* APL89 Proceedings

[3] Hui,Iverson,McDonnell,Whitney *APL\\?* APL90 Proceedings

[4] Iverson *J* Vector 7.1

[5] Cherlin *APL Trivia* APL90 Proceedings

[6] Benkard *Nonce Functions* APL90 Proceedings

[7] Benkard *Structural Experiments with Arrays of Functions* APL85 Proceedings

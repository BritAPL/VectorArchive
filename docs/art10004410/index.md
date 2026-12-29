---
vid: '10004410'
title: A Note on the Match Function in APL
authors:
- Joseph L.F. De Kerf
volume: '7'
issue: '4'
page: '133'
transcribed: from page images of VOL.7-NO.4-APRIL-1991.pdf, pages 135–139 (printed 133–137); Claude, 2026-12-29
review: draft
tags:
- language design
- standards
queries:
- In “the primitive function ∊R” (p.136) the symbol before R is garbled in print, looking like a barred l; ∊ (enlist) is supplied from the sense.
- 'Kept as printed: “concensus”, “the explicit is 1 or 0” (p.135); “August 1990. and discuss” (p.136); “1989 11-01” (p.137); references cited in parentheses but listed in square brackets.'
status: transcribed
issue_tab: n4-april-1991
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 133](../7/4/VOL.7-NO.4-APRIL-1991.pdf#page=135)*
{ .transcribed }

by Joseph L.F. De Kerf
{ .byline }

## Abstract

In SHARP APL, empty arrays of the same structure always match. In APL2-like implementations, empty arrays only match if they are of the same structure and prototype. As a compromise, the APL Working Group - designing the new standard ISO APL Extended - defines the match function such that when the arguments are empty arrays of the same structure a domain error is reported. It is suggested in this note that the definition of the match function for arrays with the same structure should be consistent with the definition of the primitive scalar function equal.

## Introduction

In ISO APL 8485 (1), the dyadic scalar function equal `Z←A=B` is defined such that, if the arguments `A` and `B` are arrays of the same structure, the explicit result `Z` is a boolean array of the same structure as the arguments, containing a 1 where the corresponding elements of `A` and `B` are equal, and 0 otherwise. If one argument is a scalar or one-item array, or if both arguments are one-item arrays, so-called scalar extension is applied. If the arguments `A` and `B` do not conform, an appropriate error message is reported. Comparison Tolerance `⎕CT` is an implicit argument.

Apparently there is no problem with this definition. With the introduction of arrays of arrays however, a controversy has arisen about the new dyadic function match `Z←A≡B`. In some implementations, empty arrays of the same structure always match. In some other implementations, empty arrays of the same structure only match if they are of the same prototype. Confronted with this controversy, the APL Working group ISO-IEC/JTC1/SC22/WG3 - designing the new standard ISO APL Extended - defines as a compromise the match function such that when the arguments are empty arrays of the same structure a domain error is reported.

## The SHARP APL Approach

In SHARP APL (2), based on the grounded array concept, the dyadic function `Z←A≡B`, if the arguments `A` and `B` are of the same structure and data, returns as explicit result `Z` a boolean scalar 1, and 0 otherwise. Two empty arrays of the same structure such as the empty character vector `''` and the empty numeric vector `⍳0` match, as they have no elements; `''≡⍳0 ←→ 1`. The definition conforms to Ken Iverson’s APL Dictionary (3).

## The NARS Approach

In APL\*PLUS NARS (4) and IBM APL2-like implementations (5), based on the floating array concept, two arguments `A` and `B` match if they are of the same structure and data, and if empty, they are of the same structure and prototype. Two empty arrays of the same structure but different prototype, such as the empty character vector `''` and the empty numeric vector `⍳0`, do not match: `''≡⍳0 ←→ 0`.

The basic idea seems to be that two arrays match if and only if they behave in the same way. For example, the first function `↑B` applied to the empty character vector `''` gives a blank, while applied to the empty numeric vector `⍳0` gives a zero, and as such they do not match. However, match doesn’t guarantee the same behaviour. For instance (the example is from a private communication by Eugene McDonnell):

```apl
      ⎕CT←1E¯13
      A←1
      B←0.999999999999999
      A≡B
1
      (1-A)≡1-B
0
```

The reason is of course that, such as for the dyadic scalar function equal, comparison tolerance `⎕CT` is an implicit argument. If comparison tolerance is set to zero, or the match function is defined as independent of comparison tolerance, two non-empty arrays of the same structure which match, always behave in the same way. And in the example given above, `A` and `B` no longer match:

```apl
      ⎕CT←0
      A←1
      B←0.999999999999999
      A≡B
0
      (1-A)≡1-B
0
```

Defining the dyadic function match as independent of comparison tolerance however would produce situations which do not conform with the definition of the dyadic scalar function equal and are unacceptable. For instance, the product of an integer with its inverse could give a result which never matches the value one:

```apl
      A←100⍴1
      B←B×÷B←⍳100
      ⎕CT←1E¯13
      A≡B
1
      ⎕CT←0
      A≡B
0
```

the discrepancies being dependent from the particular implementation used. For the implementation used in preparing this note (VAX APL Version 3 - DEC):

```apl
      A←100⍴1
      B←100
      ⎕CT←0
      (A≠B×÷B)/B
23 27 46 54 89 92
```

which means that for this implementation the identity `B×÷B←→1` does not hold for the integers listed (23-27-46-54-89-92). Consistency of the concept match with the basic idea of assuring the same behaviour seems not to be feasible.

## The ISO APL Approach

In the meantime, the APL Working Group ISO-IEC/JTC1/SC22/WG3 is preparing a new APL standard, provisionally called ISO APL Extended. At its Copenhagen Meeting in August 1990, the APL Working Group decided that “APL Extended must include the generalized array facility by defining the functions enclose `⊂` and disclose `⊃` (as defined by APL2)”. As far as the inclusion of the dyadic function match `≡` is concerned however, it was clear that it would be very difficult to come to a concensus about the controversy described.

Finally, based on an earlier proposition from Eugene McDonnell (6), it was decided to define the dyadic function match in such a way that, when the arguments are empty arrays of the same structure, a domain error is reported. This gives the implementor the opportunity to choose - as a consistent extension - whether in this case the explicit is 1 or 0. This has no sense. In addition, as Jean-Jacques Girardot stated at the APL 90 Conference (7), “it means that what the standard defines as a conforming program should not use `A≡B` without first checking the case of empty operands of the same dimensions” - an unacceptable situation.

## Suggestions

There is however a plausible solution. APL, as every higher level programming language, even assembler, contains a lot of redundancy. Redundancy increases the power of a language, but redundancy must be consistent. For the dyadic function match `A≡B` for instance, this means that its definition must be consistent with the definition of the dyadic scalar `A=B` as given above; if two arrays `A` and `B` have the same structure, they should match if and only if the conjunction `∧` of the enlist of `A=B` is 1 or `A≡B ←→ ∧/ENLIST A=B` (`ENLIST R` being a monadic function that returns as explicit result a simple vector whose elements are all the single scalars in the right argument `R` taken in eventually nested row major order, as for instance the primitive function `∊R` in some APL2-like implementations and the monadic system function `⎕ENLIST R` in VAX APL Version 3 of DEC). This gives for two empty arrays with the same structure as for instance the empty character vector `''` and the empty numeric vector `⍳0`:

```apl
      ∧/⎕ENLIST ''=⍳0
1
```

which means that those empty arrays match. Maybe the APL Working Group ISO-IEC/JTC1/SC22/WG3 could reconsider its decision taken at the Copenhagen Meeting of August 1990. and discuss this proposal of consistency which, as far as the author of this note is concerned, is a must.

## References

[1] *ISO 8485; 1989 (E); Programming Language - APL;First Edition - 1989 11-01;* Edited by A. Morrow; International Organization for Standardization - ISO, Geneva, Switzerland, 1989. See also : ISO 8485 (F).

[2] K.E. Iverson; *Composition and Enclosure; SHARP APL Technical Note SATN-41;* I.P.Sharp Associates Limited, Toronto, Ontario, 20 June 1981.

[3] K.E. Iverson; *A Dictionary of APL;* Publication No. 0402 8703 E3; I.P.Sharp Associates Limited, Toronto, Ontario, March 1987. See also: APL Quote Quad, Vol. 18, No. 1, September 1987, pp.5-40.

[4] C.M. Cheney; *APL\*PLUS Nested Arrays System - Reference Manual;* Publication No. P046-0381; STSC, Bethesda, Maryland, March 1981.

[5] D. Rabenhorst; *APL2 Language Manual - Installed User Program 5798-DJB; Publication No. SB21-3015-0 - First edition;* IBM Corporation, APL Development Department, San Jose, California, June 1982.

[6] E.E.McDonnell; *Rationale for the Match Function - Proposed text for ISO Document;* APL Working Group ISO-IEC/JTC1/SC22/WG3-N200; Dated 19 May 1988.

[7] J.J. Girardot; *Arrays and References; APL 90 Conference Proceedings,* Copenhagen, Denmark, 13-17 August 1990; Edited by P Gjerlov; APL Quote Quad, Vol. 20, No.4, July 1990, pp.161-172

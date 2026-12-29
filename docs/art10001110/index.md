---
vid: '10001110'
title: 'APL Trivia: Wimbock-APL Application Notes'
authors:
- Dan Wimbock
volume: '3'
issue: '4'
page: '111'
transcribed: from page images of VOL.3-NO.4-APRIL-1987.pdf, pages 113–115 (printed 111–113); Claude, 2026-12-29
review: draft
tags:
- humour
- language design
queries:
- The byline is printed with the name in quotation marks, ‘Dan Wimbock’.
- In the first ‘circle’ example the circle after ⌽ is printed as an underlined O, in the second as a small ○; both are transcribed ○.
- 'Kept as printed: “Further extension to non-integer arguments are anticipated”.'
status: transcribed
issue_tab: n4-april-1987
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 111](../3/4/VOL.3-NO.4-APRIL-1987.pdf#page=113)*
{ .transcribed }

by ‘Dan Wimbock’
{ .byline }

Some of the technical features of this little-known implementation were described in an earlier edition of VECTOR (April 1985); regular readers will be pleased to know that Dan has not been idle over the past two years – indeed he was unable to exhibit at APL86 due to pressure of other commitments.

The major thrust of development has been not so much in advancing technological features of the interpreter (although the ‘airborne’ generalised array implementation is an advance on both ‘floating’ and ‘grounded’ which is worth an article in its own right – maybe next year); rather it has been in emphasising useability and the pragmatic nature of this particular incarnation of APL.

An instance of this combines Dan’s interest in both Expert Systems and a new approach to ‘help’ facilities within applications.

When we look at the conventional ‘help panel’ approach we find a number of problems which limit the possibility of actually providing the assistance which our user really wants…

a) Information displayed is in a quite rigid format – once seen it can only be re-seen; if it fails to create understanding there is rarely an alternative phrasing which could shed light.

b) Analysis of the user’s problem is the user’s responsibility – the system doesn’t attempt to gain insight into why help is needed.

Dan’s view of the solution to this problem also falls into two parts,

a) The ability to construct meaningful and grammatically-correct sentences in the user’s own language.

b) A diagnostic facility which can analyze underlying problems.

Taking the first, consider a sentence encountered very early in the education process of most English-speaking humans – yet one which is only uttered under the rarest of circumstances by the most advanced computing hardware…

> ‘The cat sat on the mat’

Grammatical structure is subject-verb-object; a structure which is able to tolerate considerable distortion in terms of additional qualifiers (adjectives and adverbs), plurality (‘the cats sat on the mats’) and abstraction (‘a cat sat on a mat’). This single sentence structure is capable of embracing an immense diversity of subject matter (cats, dogs, mats, rugs, even computers) and the most advanced of technological concepts…

> ‘The X-195A computer architecture is based on 73-bit Gallium Arsenide VLSI technology’

Dan has therefore implemented a help-message-generation-facility (HMGF) which is based on this expert-system-paradigm (ESP) using Appropriate Vocabulary (AV), with pseudo-random phrase selection (PRPS) as a methodology for perceptual diagonalisation of the underlying message (invocation of the facility successively under the same stimulus does not generate repetition of the message, nor does it take the user to a deeper level before understanding of a first-order message is attained).

Taking as an example the sub-phrase structure illustrated below…

```apl
      DPY GOBLIN
.→3----------------------------------------------.
| .→2--------------. .→2-------------. .→1-----. |
| | .→3-. .→6----. | | .→3-. .→5---. | | .→3-. | |
| | |THE| |A VERY| | | |OLD| |SMALL| | | |ELF| | |
| | '---' '------' | | '---' '-----' | | '---' | |
| '∊---------------' '∊--------------' '∊------' |
'∊-----------------------------------------------'
```

This example uses the APL2-emulation mode of Wimbock-APL:

```apl
⎕APL←'APL2'
```

DPY is from Brown (1986)

The PRPS algorithm is simplicity itself:

```apl
     ∇Z←PRPS TEXT;⎕RL
[1]  ⎕RL←×/¯3↑⎕TS~0
[2]  Z←⍕(?⍴¨TEXT)⊃¨TEXT
     ∇
```

Hence:

```apl
     PRPS GOBLIN
THE SMALL ELF
     PRPS GOBLIN
A VERY OLD ELF
```

The system designer needs only feed in a suitable vocabulary in order to create a full and varied selection of relevant help messages; future extensions planned at Wimbock Enterprises include automatic extraction of vocabulary from system design documentation and utilisation of the ⎕NLT system variable to create national-language customisation (although this latter may require some work on the Generalised Grammar Interface – GGI).

The other half of the solution entails straightforward analysis of the )SI stack to determine the context of the user’s problem, and this is combined in the full implementation with a pseudo-ELIZA dialoguing technique to elicit the user’s state of mind. This is presently the subject of a patent application and Wimbock Enterprises are unable to divulge full details of the techniques and algorithms used; however Dan feels that the averagely diligent VECTOR reader should be able to devise a suitable solution fairly quickly (it is unlikely that using the full capabilities of Wimbock-APL the necessary function would be longer than &lt;PRPS&gt; above).

Reference: *Algorithms for AI in APL2*; Brown, APL86 Tutorials

*(Editor: Gettem while we gottem).*

## Recent Enhancements to Wimbock-APL

Dan has just announced a new release, containing a number of enhancements among them being…

### ⎕APL System Function

Ensures application portability from other environments; ⎕APL may be set to values ‘APL2’, ‘IPSA’, ‘STSC’, ‘VSAPL’, ‘APL68000’, ‘DYALOG’ in addition to default setting ‘WIMBOCK’. When set all symbols are interpreted in the context of the parent implementation. Attempts to set ⎕APL to an unrecognized value will result in a DOMAIN ERROR, e.g.

```apl
        ⎕APL←'IAPL'
DOMAIN ERROR
        ⎕APL←'IAPL'
            ^
```

### Monadic iota domain extended

Negative integers:

```apl
      ⍳¯5
¯1 ¯2 ¯3 ¯4 ¯5
```

Complex integers:

```apl
      ⍳2J2
1J1 1J2
2J1 2J2
```

Further extension to non-integer arguments are anticipated ‘soon’.

### ‘And So Forth’ Operator

This is a new niladic operator intended to improve productivity at the function definition stage; it is only available on the dedicated Wimbock-APL Machine and takes advantage of the advanced AI features of the machine. At any point during function definition when it is obvious to the programmer how to continue the ‘and so forth’ operator may be invoked, for example:

```apl
[12] ABC←1 2 1⍉XYZ
[13] XYZ←⌽¨⍳0J10
[14] ...
[21] ⎕←⍴XYZ
```

Control of function definition is regained by the programmer at the explicit line number entered. This feature has been incorporated to make Wimbock-APL more attractive to conventional systems analysts and Dan wishes to express his gratitude to his supervisors in earlier years for making him aware of the usefulness of this notation.

### ‘Circle’ reclassified as an operator

This is an enabling move for a further generalisation of array structure (away from rectangularity to a more general ovoid form); in the present implementation its usefulness is limited, but for example

```apl
      90⌽○2 2⍴⍳4
3 4
1 2
```

Note that this assumes prior use of the ⎕ANGLES system variable which allows user choice between radians and degrees as measure of rotation.

Note also that domain is severely restricted with present array limitations

```apl
      87⌽○2 2⍴⍳4
DOMAIN ERROR
      87⌽○2 2⍴⍳4
         ^
```

---
vid: '10001090'
title: The Outside World
authors:
- Dick Bowman
volume: '3'
issue: '4'
page: '57'
transcribed: from page images of VOL.3-NO.4-APRIL-1987.pdf, pages 59–71 (printed 57–69); Claude, 2026-12-29
review: draft
tags:
- system interfaces
- graphics
- mathematics and statistics
queries:
- The Contents page gives p.56, which is the introduction to Recent Meetings; the article begins on p.57. The introduction is not included here.
- Underlined names in Figure 7 (OLDCP, CP, DEV, DTYPE, NEWLINE, IDLES, ESC, ASCIICON) are transcribed with a combining low line.
- 'Kept as printed: “diplays”; in Figure 4, `ZREQ[1]` in line [19] and `ERR(` for `ERR:` in line [21]; in Figure 5, `A[A[;K]` in line [12] (`A←A[;K]` in Figure 13); in Figure 7, “SPECOIFIC”.'
- In Figure 9 the dot-matrix characters 8 and B, and 0, O and D, are hard to tell apart. The least certain is the B of 49B06D in row D.
- The page breaks within Figures 1, 5, 7 and 11 are closed up, and the repeated caption “Figure 11. CLIST &lt;ENT&gt; (continued)” is omitted.
status: transcribed
issue_tab: n4-april-1987
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 57](../3/4/VOL.3-NO.4-APRIL-1987.pdf#page=59)*
{ .transcribed }

by Dick Bowman
{ .byline }

A feature becoming commonplace in newer APLs is the ability to use routines written in other languages. The object of this paper is to review some limited experience in using these features, suggest where the benefits to APL lie and pose some questions about the applicability of this sort of link.

There is no pretence that this is an exhaustive survey – it is merely the collection of some recent experience.

## 1. APL\*PLUS/PC Assembler Functions

An expected corollary of the ⎕CALL system function is that use of assembler routines in appropriate places should lead to some speedup in application processing. Certainly use of the &lt;CSSMATML&gt; routine described in the STSC documentation and incorporated in their distributed &lt;INPUT&gt; workspace had helped lead to this expectation.

Some experimentation with the ASMFNS distributed workspace was inconclusive. There was a measurable performance increase with test data but in the context of an application (where function calls were frequent, but arguments were brief) the achieved improvement was judged unjustifiable in contrast to the effort which would have been required to implement the necessary changes. My problem seemed to centre around wanting to use routines subtly different from those provided in pre-written form; not having the patience or skills to write my own Assembler routines I burdened those that I used down with APL prologues and epilogues converting data between what I had and what was wanted.

Questions:

- Does anyone have a good reliable way of measuring performance on the IBM PC – can we see quantification of the speed gains achievable?
- How much effort is required to learn enough Assembler to be able to cost-effectively integrate APL and Assembler if performance is the only criterion?

## 2. IBM ICU

In their manuals IBM provide an example of a function which can invoke ICU to produce routine ‘business’ graphics diplays; it’s a little rudimentary, suffering lack of flexibility. Straightforward generalisation produces the &lt;CHART&gt; function (see Figure 1); a little more work results in &lt;CHARTFREE&gt; (Figure 2) which handles ‘free data’ (to use the vernacular). A description and examples of use are shown in Figure 3; the most useful mode of operation, of course, is with pre-defined chart formats.

For all its faults – the main one being that there seems to be absolutely no scope to extend its capabilities – being able to link direct to a pre-written graphics package (and one used by lots of people in non-APL applications) carries obvious benefits.

One notes with interest that future plans for ICU appear to be along the lines of integrating more capability into it; in the context of the infamous ‘line smoothness – enter a number from 1 to 99’, one wonders whether a more desirable evolution path would be as an appendage to programming systems with flexibility and rigour than for ICU to grow into yet another ‘all-purpose’ system with its own rules, idiosyncrasies and expertise.

## 3. APL2 ⎕NA

APL2 Release 2 introduced the facility to call programs written in other languages, Assembler and Fortran (with some restrictions) from both CMS and TSO, REXX from CMS only (my personal experience is limited to use within TSO). The potential is very attractive – by contrast to previous excursions by IBM APLs into the outside world, the implementation was surprisingly clean. The most awkward part of the process was to come to terms with the format of the NAMES file which provides the cross-relation between APL variables and Fortran/Assembler arguments and results – the best advice I can offer is to work your way into it gradually with programs which you are familiar with and which are under your control.

Once you’re over the hurdle of setting up properly-formed NAMES file entries (more plentiful examples in the documentation would help) usage is simplicity personified.

For example, given a Fortran subroutine which we want to call &lt;NELLY&gt; all that’s necessary is to type:

```apl
3 11 ⎕NA 'NELLY'
```

You now effectively have a locked function named &lt;NELLY&gt; which (assuming that the Fortran routine has been properly link-edited into a library which you have allocated) you can treat just as if it had all along been written in APL. The left argument to ⎕NA is presently a little over-elaborate (the 3 means that you want to create a function; the 11 that your victim is a Fortran or Assembler routine); one awaits future extension with great anticipation. Having the function not only can you use it, you can move it around with )LOAD, )COPY and )PCOPY.

Having got the feature, and knowing how to use it, what does it give in return? Essentially three things:

### a) Doing Things Faster

This is the obvious payoff – given a utility function you can avoid interpreter overhead. Equally obviously it should be possible to measure the performance gain; a place to start is the example provided in the IBM manuals. Compiling and linking were straightforward (we’re using MVS/XA and I found that it was only necessary to specify AMODE(31) at the link-edit stage, which is a slight departure from the official word, and may well be installation-sensitive. As an aside, the state of the Fortran art vis-a-vis Fortran66/Fortran77/VSFortran/XA is a veritable quagmire – I’ve (temporarily?) adopted the ultra-conservative line of compiling and link-editing what I need myself rather than rely on standard libraries, at least I have only myself to blame.

Comparison with equivalent APL was that with vector arguments up to 10 elements there was a very slight advantage to the Fortran which steadily widened as the argument length increased until at 1000 elements the Fortran was about 2.5 times faster. Bear in mind that:

i) You have to do a little preparatory work in APL setting up arguments that the Fortran can swallow (this is universal and can lead to APL being a better performer than compiled code in the right, and not uncommon, circumstances).

ii) The Fortran routine (as written) has an upper bound on argument length which is not there for the APL (within reason).

One could be contentious at this point and ponder the relative values of APL compilers against making wider use of facilities like this – but I don’t really think that ‘doing it faster’ is in any way the major attraction of the feature.

### b) Doing Things Better

This is what gets much closer to the point; there’s a vast legacy of pre-written code in other languages which performs well-defined tasks to a predictable standard. We don’t have to rewrite it all in APL and we can be confident of accuracy. Given the CEGB situation as a case in point – here’s a list of bought-in software which is available to anyone developing Fortran software on the system:

| | |
|---|---|
| NAG Library | Mathematical/Scientific Subroutines |
| NAG Graphics | Graphical Supplement |
| Harwell Library | AERE main software library |
| FACSIMILE | Ordinary Differential Equations |
| EISPACK | Eigenvalue Analysis Solutions |
| REDUCE | Computer Algebra |
| DASL | Data Approximation Subroutines |
| MINITAB | Interactive Statistics |
| IBMSSP | IBM Scientific Subroutines |
| GLIM | Statistical model building |
| GENSTAT | Statistical model building |

It’s nothing like a complete list, libraries like NAG contain hundreds of routines themselves, and it’s all available now to the APL user as well. Why does this matter?

Here’s an example:

The Generating Board owns many cooling towers at power stations; they’re hundreds of feet high and have walls of reinforced concrete less than six inches thick. The problem is to deduce a complete wall profile from accurate measurement at a few select positions; we had a Fortran program which could do this and was of satisfactory accuracy, but it didn’t return the figures in a machine-readable format which we could use for further analysis; we needed a new program of comparable accuracy and for a variety of reasons APL was the preferred development route.

The obvious technique to use was a spline-fit (which was also what our existing program used); immediate candidates were in IBM’s GRAPHPAK workspace and Gilman and Rose. But the problem was that neither of these got within an acceptable margin of our original program (which had had exhaustive checks for accuracy). Up to this point one had had a certain amount of faith in the accuracy of these routines.

NAG offered a pair of routines (E01BAF and E02BBF) which seemed to fit the bill (they are intended for use as a pair); Figure 4 shows them in context of being used (most of the activity in the APL is to marshall the various arguments and set up space for results). It also points up the shortcoming of such a lot of scalar programming; E02BBF is a one-shot subroutine and you loop around (I guess “each” might be useable by the brave – but I was under time constraints to deliver).

At the end of the day results agree well with our target performance.

Another example using NAG routines is the &lt;POLYFIT&gt; function shown in Figure 5 – what makes this relevant being that it provides the solution to the APL2 “domino” problem which I raised in an earlier issue. Whereas a naively-coded APL2 function failed to fit a curve after order 2, with VSAPL and APL\*PLUS/PC carrying on to order 5 – on the specific data in the previous discussion &lt;POLYFIT&gt; was willing to produce results all the way up to order 10. To save effort with pencil and graph paper, Figure 6 shows a calculated third-order fit to the data.

Again some oddities that you find when you use pre-written code: &lt;E02ADF&gt; is happy to provide an array result giving coefficients all the way up to your desired order, whereas the closely related &lt;E02AEF&gt; resolutely insists on taking single x-values only.

Note that the passing of time since writing &lt;RCALC&gt; has led to a slightly more confident coding style.

Question – How much APL code is ‘good enough’ and how much fails if accuracy constraints are rigorous?

### c) Doing Things You Couldn’t Otherwise

Again an example:

We make extensive use of Tektronix (and other) graphics terminals, which operate in response to sequences of ASCII characters. Back in the old days of VSPC/VSAPL this was no problem; type:

```
)VSPC PUNCH CONTROL
```

and what you send arrives at the terminal untranslated, unadulterated and uncontaminated.

Migration to TSO/APL2 brought BIG TROUBLE (parenthetically, this is the only conversion problem which has ever worried us) – if it wasn’t printable it got mangled. We had an investment in graphics hardware and at the time (this is now changing dramatically) some reluctance to get involved with IBM ‘graphics’ terminals (because they really weren’t graphics terminals).

Some IBM conversion manuals told us where the problem came from (‘a TPUT with EDIT’) and led us off in the general direction of writing an AP which would bypass the problem. We never really got anywhere (our friendly SE offered to sell us a few 3277/GAs) and APL2 Release 2 came along, accompanied by an unattributed verbal remark that ⎕NA made our problem trivial. We didn’t really see this, but there was also an offer of IBM sorting the problem out for us at a fee of £77 a manhour; we figured that if knowing this sort of thing let you earn £77 an hour we’d like some of the action for ourselves.

Fortunately (?) we have a well-endowed Fortran system, and the Fortran graphics people had got round the problem themselves some years earlier; so what we did was to use their solution and ⎕NA to reach it. The outcome is shown in Figure 7; &lt;DRAWABS&gt; is a device-independent function which draws a line to a specified point.

With device type specified in global &lt;dev&gt;, function &lt;DRAWABST4107&gt; constructs specific code for the Tektronix 4107 terminal; it gets translated to ASCII by the &lt;ASCIIOUT&gt; function before finally being chopped into 256-byte (maximum imposed by the assembler routine) chunks by &lt;OUT&gt; for transmission to the terminal by external function &lt;VTADEO31&gt;. Apologies for the convoluted route, the bug(s) and the extraneous code. Note again the imposition of finite size limits and the consequent loop potential of the APL code (in practice this application very rarely wants to send a string of more than 256 characters in one go – ideally we should also do some blocking for transmission, but we don’t).

The associated Assembler code is shown in Figures 8 and 9; there is some allegation that one or two of the translate table entries are incorrect.

At the end of the day it really was trivial, but we didn’t ever get to see the £77 either.

## 4. APL2 )EDITOR

IBM Reference documents for APL2 contain sketchy comment about use of ‘any operating system editor that you choose to use’ for function and operator editing; curiosity led to investigation of this feature. The IBM literature seems somewhat imprecise – what follows here is an attempt to provide a specific example of use of the feature in one specific installation; the environment is TSO with Release 1 of ISPF, the objective is to use the ISPF editor to edit an APL function.

a) Augment standard CLISTs with a few of your own; Figure 10 shows the necessary TSO allocation and this is best done before invoking APL. There are two new CLISTs involved, called &lt;ENT&gt; and &lt;CEDIT&gt;, shown in Figures 11 and 12 – the IBM manuals lead one to the impression that &lt;CEDIT&gt; would suffice, but this wasn’t the case; &lt;ENT&gt; is excessively complex and repeats some dataset allocation needlessly – what you see here is something which works rather than a honed-down version.

b) Specify the name of the editor you want to use with the )EDITOR command – in this instance the name is &lt;ENT&gt;

c) Edit as required; a typical display is shown in Figure 13.

Having gone to all this trouble, the results are none too exciting; first intimation of trouble being the time elapsing between wanting to edit and being able to.

Very ad-hoc timing comparisons for a simple editing exercise gave the following results:

```
)EDITOR 1            29 ms
)EDITOR 2           235 ms
)EDITOR ENT         989 ms
```

An obvious candidate for speedup is the excessive amount of work in the &lt;ENT&gt; CLIST; some experimentation with chopping this about (and also taking the hint in the IBM manual) was none too conclusive; my personal resolution has been to avoid the facility until either someone shows me that it can be made to work satisfactorily or I can find a strong reason for needing to use the ISPF editor to edit APL objects.

Further reflection leads me to the opinion that my &lt;MYALLOC&gt; and &lt;ENT&gt; CLISTs are pretty awful, but I remain dubious that refinement would lead to this route becoming my preferred editor – I feel that the overhead of creating and using data files must slow things up ultimately. But I stress that this is all based on very limited experience in one environment – Phil Last tells me that use of the CMS editor is preferable to )EDITOR 2 in a CMS environment (again with a proviso or two); I suspect that if I were invoking APL2 from within ISPF (rather than the other way about) there could be a different conclusion.

Question – Aside from the option of newcomers to APL using a familiar editor what is this feature for?

## Acknowledgements

My colleagues John Dedman and David Leal for their patience in the face of my ignorance of Fortran programming and ISPF; Gill Darbyshire for doing the spadework on &lt;POLYFIT&gt; as a first task in APL.

## References

1. *STSC APL\*PLUS/PC System Reference Manual*
2. *APL2 Programming: Language Reference*; IBM Corporation; SH20-9227
3. *APL2 Programming: System Services Reference*; IBM Corporation; SH20-9218
4. *APL2 Programming: Using the Supplied Workspaces*; IBM Corporation; SH20-9233
5. *APL – An Interactive Approach*; Gilman and Rose; Wiley
6. *NAG Fortran Library Manual*; Numerical Algorithms Group
7. *VECTOR Vol 3 No 1*, Page 99; Technical correspondence.

## Figures

*Figure 1. The &lt;CHART&gt; function*

```apl
     ∇ CHART W;CHRTCTL;CTL;DAT;DATACTL;HEADING;KEYS;LABELS;RC;X;Y;⎕IO
[1]    ⎕IO←1
[2]    →(2∧.=RC←126 ⎕SVO 2 3 ⍴'CTLDAT')/SHAREOK
[3]    'AP126 NOT SHARING'
[4]    →0
[5]   SHAREOK:X←2⊃W
[6]    Y←(¯2↑ 1 1 ,⍴Y)⍴Y←3⊃W
[7]    CHRTCTL←76⍴' '
[8]    CHRTCTL[⍳4]←4 IO 0                 ⍝ VERSION OF ICU
[9]    CHRTCTL[4+⍳4]←4 IO 2               ⍝ ICU FUNCTION REQUIRED
[10]   CHRTCTL[8+⍳4]←4 IO 0               ⍝ PFKEY INFORMATION DISPLAY
[11]   CHRTCTL[12+⍳4]←4 IO 0              ⍝ SAVE/RESTORE PERMITTED
[12]   CHRTCTL[16+⍳8]←8↑1⊃W               ⍝ NAME OF SAVED FORMAT
[13]   CHRTCTL[25]←'*'                    ⍝ NAME OF SAVED CHART DATA
[14]   CHRTCTL[32+⍳4]←4 IO 0              ⍝ TIED OR FREE DATA
[15]   CHRTCTL[36+⍳4]←4 IO 1↑⍴Y           ⍝ NUMBER OF COMPONENTS
[16]   CHRTCTL[40+⍳4]←4 IO⍴X              ⍝ NUMBER OF X ELEMENTS
[17]   CHRTCTL[44+⍳4]←4 IO ¯1↑⍴5⊃W        ⍝ LENGTH OF EACH KEY
[18]   CHRTCTL[48+⍳4]←4 IO ¯1↑⍴6⊃W        ⍝ LENGTH OF EACH LABEL
[19]   CHRTCTL[52+⍳4]←4 IO⍴HEADING←4⊃W    ⍝ LENGTH OF CHART HEADING
[20]   CHRTCTL[57]←'*'                    ⍝ PRINTER OR GDF FILE NAME
[21]   CHRTCTL[64+⍳12]←,4 IO 0 80 2       ⍝ PRINTER DEPTH, WIDTH, COPIES
[22]   DATACTL←0⍴0
[23]   KEYS←,5⊃W
[24]   LABELS←,6⊃W
[25]   DAT←CHRTCTL,KEYS,LABELS,HEADING
[26]   Y←,Y
[27]   CTL←¯10,(⍴CHRTCTL),(⍴DATACTL),DATACTL,(⍴X),X,(⍴Y),Y,(⍴KEYS),(⍴LABELS),⍴HEADING
[28]   RC←CTL
     ∇
```

*Figure 2. The &lt;CHARTFREE&gt; function*

```apl
     ∇ CHARTFREE W;CHRTCTL;CTL;DAT;DATACTL;HEADING;KEYS;LABELS;RC;X;Y;⎕IO
[1]    ⎕IO←1
[2]    →(2∧.=RC←126 ⎕SVO 2 3 ⍴'CTLDAT')/SHAREOK
[3]    'AP126 NOT SHARING'
[4]    →0
[5]   SHAREOK:X←2⊃W
[6]    Y←(¯2↑ 1 1 ,⍴Y)⍴Y←3⊃W
[7]    CHRTCTL←76⍴' '
[8]    CHRTCTL[⍳4]←4 IO 0                 ⍝ VERSION OF ICU
[9]    CHRTCTL[4+⍳4]←4 IO 2               ⍝ ICU FUNCTION REQUIRED
[10]   CHRTCTL[8+⍳4]←4 IO 0               ⍝ PFKEY INFORMATION DISPLAY
[11]   CHRTCTL[12+⍳4]←4 IO 0              ⍝ SAVE/RESTORE PERMITTED
[12]   CHRTCTL[16+⍳8]←8↑1⊃W               ⍝ NAME OF SAVED FORMAT
[13]   CHRTCTL[25]←'*'                    ⍝ NAME OF SAVED CHART DATA
[14]   CHRTCTL[32+⍳4]←4 IO 1              ⍝ TIED OR FREE DATA
[15]   CHRTCTL[36+⍳4]←4 IO⍴X              ⍝ NUMBER OF COMPONENTS
[16]   CHRTCTL[40+⍳4]←4 IO⍴∊X             ⍝ NUMBER OF X ELEMENTS
[17]   CHRTCTL[44+⍳4]←4 IO ¯1↑⍴5⊃W        ⍝ LENGTH OF EACH KEY
[18]   CHRTCTL[48+⍳4]←4 IO ¯1↑⍴6⊃W        ⍝ LENGTH OF EACH LABEL
[19]   CHRTCTL[52+⍳4]←4 IO⍴HEADING←4⊃W    ⍝ LENGTH OF CHART HEADING
[20]   CHRTCTL[57]←'*'                    ⍝ PRINTER OR GDF FILE NAME
[21]   CHRTCTL[64+⍳12]←,4 IO 0 80 2       ⍝ PRINTER DEPTH, WIDTH, COPIES
[22]   DATACTL←∊⍴ ¨ X
[23]   KEYS←,5⊃W
[24]   LABELS←,6⊃W
[25]   DAT←CHRTCTL,KEYS,LABELS,HEADING
[26]   X←∊X
[27]   Y←∊Y
[28]   CTL←¯10,(⍴CHRTCTL),(⍴DATACTL),DATACTL,(⍴X),X,(⍴Y),Y,(⍴KEYS),(⍴LABELS),⍴HEADING
[29]   RC←CTL
     ∇
```

*Figure 3. How to use &lt;CHART&gt;*

The &lt;CHART&gt; function provides a link to the IBM CHART utility.

Prerequisite: If you wish to save or retrieve chart format definitions you must have a file called &lt;tsoid.CHART.ADMCFORM&gt; allocated to the ddname &lt;ADMCFORM&gt;. This is done automatically if the workspace is used stand-alone (see &lt;LX&gt; for specifics).

Note that terminology is CHART-terminology; for a full description of facilities consult the relevant IBM manuals.

To draw a chart:

```
CHART name xvalues yvalues heading key labels
```

where:

- &lt;name&gt; – either ‘\*’ (do not use a stored chart format) or name of stored chart format
- &lt;xvalues&gt; – vector of xvalues (at present this link is restricted to ‘tied’ data)
- &lt;yvalues&gt; – either vector of yvalues or matrix with each row of the matrix a set of yvalues. Missing values are enterable as 1E72.
- &lt;heading&gt; – Overall title for the chart. May be elided by entering as ''
- &lt;key&gt; – Chart key (matrix with one row for each key). May be elided by entering as ''.
- &lt;labels&gt; – Chart labels (matrix with one row for each label). May be elided by entering as ''.

For example:

```apl
NAME←'*'
X←⍳5
Y←5⍴?100
HEADING←'FIVE RANDOM NUMBERS'
KEY←1 6⍴'RANDOM'
LABELS←5 1⍴'ABCDE'
CHART NAME X Y HEADING KEY LABELS
```

Function &lt;CHARTFREE&gt; provides an experimental equivalent for free data. Syntax of usage is the same, but both &lt;xvalues&gt; and &lt;yvalues&gt; are nested vectors; for example:

```apl
X←(1 2 3) (4 5 6 7)
Y←(?3⍴100) (?4⍴200)
CHARTFREE '*' X Y '' '' ''
```

*Figure 4. &lt;RCALC&gt; – using E01BAF and E02BBF*

```apl
     ∇ Z←RCALC;M;X;Y;K;C;LCK;WRK;LWRK;IFAIL;I;RES
[1]   ⍝ R J BOWMAN - CALCULATE SPLINE-FIT RADIUS AT REQUIRED HEIGHTS
[2]    M←(⍴ZACT)
[3]    X←ZACT
[4]    Y←RACT
[5]    K←(4+M)⍴0.1
[6]    C←(4+M)⍴0.1
[7]    LCK←4+M
[8]    WRK←(16+6×M)⍴0.1
[9]    LWRK←16+6×M
[10]   IFAIL←0
[11]   RES←E01BAF M X Y K C LCK WRK LWRK IFAIL
[12]   K←⊃RES[1]
[13]   C←⊃RES[2]
[14]   I←0
[15]   Z←⍳0
[16]  NEXT:→((I←I+1)>⍴ZREQ)↑0
[17]   →(ZREQ[I]>⌈/ZACT)↑ERR
[18]   S←0.1
[19]   Z←Z,⊃(E02BBF(4+M)K C(ZREQ[1])S IFAIL)[1]
[20]   →NEXT
[21]   ERR(Z←Z,0
[22]   →NEXT
     ∇
```

*Figure 5. The &lt;POLYFIT&gt; function*

```apl
     ∇ Z←DEG POLYFIT XY;A;I;IFAIL;K;NEXTL;P;S;W;W1;W2;X;Y;⎕IO
[1]   ⍝POLYNOMIAL FIT
[2]    ⎕IO←1
[3]    K←1+DEG
[4]    (X Y)←XY
[5]    W←(⍴X)⍴1             ⍝ WEIGHTS
[6]    W1←(3,⍴X)⍴0          ⍝ REQUIRED WORK AREA
[7]    W2←(2,K)⍴0           ⍝ REQUIRED WORK AREA
[8]    A←(2⍴K)⍴0            ⍝ RESULTS AREA [1]
[9]    S←K⍴0                ⍝ RESULTS AREA [2]
[10]   IFAIL←0              ⍝ RESULTS AREA [3]
[11]   (A S IFAIL)←E02ADF(⍴X)K K X Y W W1 W2 A S IFAIL
[12]   A[A[;K]              ⍝ REQUIRED COLUMN ONLY
[13]   I←1
[14]   Z←(⍴X)⍴0
[15]   X←X XCAP⍳⍴X          ⍝ NAG 'NORMALISATION'
[16]   NEXTL←((⍴X)⍴NEXT),0
[17]  NEXT:(P IFAIL)←0
[18]   (P IFAIL)←E02AEF K A X[I]P IFAIL
[19]   Z[I]←P
[20]   →NEXTL[I←I+1]
[21]
     ∇

     ∇ Z←X XCAP I
[1]   ⍝ 'NORMALISATION' - AS IN NAG MANUAL
[2]    Z←((X[I]-⌊/X)-(⌈/X)-X[I])÷(⌈/X)-⌊/X
     ∇
```

*Figure 6. The results of using &lt;POLYFIT&gt;*

![Graph titled Curve-fit example: original data for 1985 to 1995 plotted as crosses between 34 and 43, with a smooth third-order curve rising from 36 to about 40](figure6.jpg)

*Figure 7. Achieving ASCII output to Tektronix 4107*

```apl
     ∇ DRAWABS A;D
[1]   ⍝ DRAW TO POSITION <A>
[2]    O̲L̲D̲C̲P̲←C̲P̲
[3]    C̲P̲←A
[4]    A←CONNDC A
[5]    ⍎'OUT ASCIIOUT (DRAWABS',D̲E̲V̲,' A),D̲T̲Y̲P̲E̲↓N̲E̲W̲L̲I̲N̲E̲'
[6]    D←⎕DL I̲D̲L̲E̲S̲×0.1
     ∇

     ∇ R←DRAWABST4107 A
[1]   ⍝ T4107-SPECOIFIC <DRAWABS>
[2]    R←E̲S̲C̲,'LG',T4107CODE A
     ∇

     ∇ Z←ASCIIOUT W
[1]   ⍝ CONVERSION FOR ASCII OUTPUT
[2]    Z←⎕AV[A̲S̲C̲I̲I̲C̲O̲N̲[⎕AV⍳W]]
     ∇

     ∇ OUT STRING;L
[1]   ⍝ SEND <STRING> TO TERMINAL
[2]
[3]    STRING←,STRING
[4]   NEXT:→(0=⍴STRING)↑0 ⍝ <VTADEO31> HAS INTERNAL 256-BYTE LIMIT
[5]    L←256⌊⍴STRING
[6]    VTADEO31 L(L↑STRING)
[7]    STRING←L↓STRING
[8]    →NEXT
     ∇
```

*Figure 8. Assembler code to run VTADEO – part 1*

```
********************************** TOP OF DATA *********************-CAPS ON-**
*--------CSECT VTADEO--------------------------------------------------
***********************************************************************
*        FILE VTADEO SET UP 11/4/85 FOR VTAM/NTO GRAPHICS             *
*        SIMILAR TO TCAM ADEOUT, EXCEPT DIFFERENT TRANSLATE           *
*        TABLES.                                                      *
***********************************************************************
VTADEO   CSECT
         DS    0H
         STM   14,12,12(13)
         BALR  12,0
         USING *,12
         ST    13,SAV+4
         LA    13,SAV
         L     9,=V(VTRASA)
         L     5,=A(BUFFER)
         LM    7,8,0(1)            R7 IS A(LEN), R8 IS A(BUFFER)
         L     7,0(7)
         LR    0,7
LOOP     MVC 0(1,5),3(8)           PACK THE OUTPUT ARRAY
         LA    5,1(5)              INCREMENT
         LA    8,4(8)
         BCT   7,LOOP              TEST
         TR    BUFFER(256),0(9)    CONVERT FROM ASCII
         L     1,ADDR
         N     0,SIZE
         TPUT  (1),(0),R           REQUEST THE OUTPUT
         L     13,SAV+4
         LM    14,12,12(13)
         BR    14
SAV      DS    18F
ADDR     DC    X'02'
         DC    AL3(BUFFER)
BUFFER   DS    256C
SIZE     DC    X'0000FFFF'
         END
******************************** BOTTOM OF DATA ********************-CAPS ON-**
```

*Figure 9. Assembler code to run VTADEO – part 2*

```
********************************** TOP OF DATA *********************-CAPS ON-**
VTRASA   CSECT
         SPACE 15
*       THIS FILE IS VTRASA.                       GRA 4/85
*        TRANSLATE TABLE FOR TSO/VTAM/NTO GRAPHICS OUTPUT
*
*                 0 1 2 3 4 5 6 7 8 9 A B C D E F
         DC    X'00010203372D2E2F1605250B0C0D0E0F' 0
         DC    X'101112133C3D322618193F271C1D1E1F' 1
         DC    X'404F7F7B5B6C507D4D5D5C4E6B604B61' 2
         DC    X'F0F1F2F3F4F5F6F7F8F97A5E4C7E6E6F' 3
         DC    X'7CC1C2C3C4C5C6C7C8C9D1D2D3D4D5D6' 4
         DC    X'D7D8D9E2E3E4E5E6E7E8E94AE05A5F6D' 5
         DC    X'79818283848586878889919293949596' 6
         DC    X'979899A2A3A4A5A6A7A8A9C06AD0A107' 7
         DC    X'00010203372D2E2F1605250B0C0D0E0F' 8
         DC    X'101112133C3D322618193F271C1D1E1F' 9
         DC    X'405A7F7B5B6C507D4D5D5C4E6B604B61' A
         DC    X'F0F1F2F3F4F5F6F7F8F97A5E4C7E6E6F' B
         DC    X'7CC1C2C3C4C5C6C7C8C9D1D2D3D4D5D6' C
         DC    X'D7D8D9E2E3E4E5E6E7E8E979CF49B06D' D
         DC    X'BF818283848586878889919293949596' E
         DC    X'979899A2A3A4A5A6A7A8A98B4F9B5F07' F
         END
******************************** BOTTOM OF DATA ********************-CAPS ON-**
```

*Figure 10. TSO Allocation*

```
********************************** TOP OF DATA *********************-CAPS ON-**
PROC 0                                                                  00030000
 FREE F(SYSPROC)                                                        00360000
 ALLOC F(SYSPROC) DA('HCCK016.CLISTS',              +                   00450000
                     'HCCK.ISPF.LIBRN.CLIST',       +                   00460000
                     'SYSC.TSOEA.CONTROL',          +                   00470000
                     'SYSB.SPF.V1R1M0.CLIB',        +                   00471000
                     'SYSB.ISR.V1R1M0.ISRCLIB')   SHR                   00480000
******************************** BOTTOM OF DATA ********************-CAPS ON-**
```

*Figure 11. CLIST &lt;ENT&gt;*

```
********************************** TOP OF DATA *********************-CAPS ON-**
PROC 1 DSN                                                              00030003
 CONTROL MAIN MSG NOPROMPT                                              00040000
 EJECT                                                                  00050000
 CONTROL NOMSG NOPROMPT                                                 00060000
 ERROR OFF                                                              00070000
 SET &DSNAME = ISPF.FULLTSO.PROFILE.&SYSUID                             00080000
 SET &DSVOL = TSM06                                                     00090000
 SET &DSUNIT = 3350                                                     00100000
 FREE F(ISPPROF)                                                        00110000
 ALLOC FI(ISPPROF) DA('&DSNAME.') OLD                                   00120000
 FREE F(SPFK)                                                           00300000
 ALLOC F(SPFK) DA(*)                                                    00310000
 GO TO IPOF                                                             00320000
 ALLOT: ERROR RETURN                                                    00330000
 ALLOC F(SPFK) DA(*)                                                    00340000
 FREE F(VK)                                                             00350000
 FREE F(SYSPROC)                                                        00360000
 FREE F(ISPLLIB)                                                        00370000
 FREE F(ISPPLIB)                                                        00380000
 FREE F(ISPMLIB)                                                        00390000
 FREE F(ISPSLIB)                                                        00400000
 FREE F(ISPTLIB)                                                        00410000
 FREE F(ISPPROF)                                                        00420000
 FREE F(SYSABEND)                                                       00430000
 CONTROL MSG NOPROMPT                                                   00440000
 ALLOC F(SYSPROC) DA('HCCK016.CLISTS',              +                   00450000
                     'HCCK.ISPF.LIBRN.CLIST',       +                   00460000
                     'SYSC.TSOEA.CONTROL',          +                   00470000
                     'SYSB.SPF.V1R1M0.CLIB',        +                   00471000
                     'SYSB.ISR.V1R1M0.ISRCLIB')   SHR                   00480000
 ALLOC F(ISPLLIB) DA('HCCK015.ISPF.LOAD',           +                   00490000
                     'SYSB.ISR.V1R1M0.ISRLOAD',     +                   00500000
                     'SYSB.ISP.V1R1M0.ISPLOAD')   SHR                   00510000
 ALLOC F(ISPPLIB) DA('HCCK015.PANELS',              +                   00520000
                     'HCCK.ISPF.LIBRN.PANEL',       +                   00530000
                     'SYSB.ISR.V1R1M0.ISRPLIB',     +                   00540000
                     'SYSB.ISP.V1R1M0.ISPPLIB')   SHR                   00550000
 ALLOC F(ISPMLIB) DA('HCCK015.MESSAGES',            +                   00560000
                     'HCCK.ISPF.LIBRN.MESSAGE',     +                   00570000
                     'SYSB.ISR.V1R1M0.ISRMLIB',     +                   00580000
                     'SYSB.ISP.V1R1M0.ISPMLIB')   SHR                   00590000
 ALLOC F(ISPSLIB) DA('HCCK015.SKELETON',            +                   00600000
                     'HCCK.ISPF.LIBRN.SKELETON',    +                   00610000
                     'SYSB.ISR.V1R1M0.ISRSLIB',     +                   00620000
                     'SYSB.ISP.V1R1M0.ISPSLIB')   SHR                   00630000
 ALLOC F(ISPTLIB) DA('SYSB.ISR.V1R1M0.ISRTLIB',     +                   00640000
                     'SYSB.ISP.V1R1M0.ISPTLIB')   SHR                   00650000
 ALLOC F(ISPPROF) DA('&DSNAME.') OLD                                    00660000
 ALLOC F(SYSABEND) DUMMY                                                00670000
 IPOF: ATTN OFF                                                         00680000
 EJECT                                                                  00690000
 ISPSTART CMD(CEDIT)                                                    00700002
 FREE F(ISPLLIB)                                                        00710000
 FREE F(ISPPLIB)                                                        00720000
 FREE F(ISPMLIB)                                                        00730000
 FREE F(ISPSLIB)                                                        00740000
 FREE F(ISPTLIB)                                                        00750000
 FREE F(ISPPROF)                                                        00760000
 FREE F(SYSABEND)                                                       00770000
 CONTROL NOMSG NOPROMPT                                                 00780000
 FREE F(SYSPOS)                                                         00790000
 ALLOC F(SYSPOS) DA('TSOEASY.&SYSUID..DATA') SHR                        00800000
 L2:ERROR RETURN                                                        00810000
 CONTROL NOMSG NOPROMPT                                                 00820000
 EXIT CODE (0)                                                          00830000
 END                                                                    00840000
******************************** BOTTOM OF DATA ********************-CAPS ON-**
```

*Figure 12. CLIST &lt;CEDIT&gt;*

```
********************************** TOP OF DATA *********************-CAPS ON-**
PROC 0                                                                  00010000
  ISPEXEC EDIT DATASET('HCCK016.APL2.EDIT')                             00020001
******************************** BOTTOM OF DATA ********************-CAPS ON-**
```

*Figure 13. The final result – editing an APL object*

```apl
****** **************************** TOP OF DATA *****************************
000001  Z←DEG POLYFIT XY;A;I;IFAIL;K;NEXTL;P;S;W;W1;W2;X;Y;⎕IO ⍝POLYNOMIAL FIT
000002  ⎕IO←1
000003  K←1+DEG
000004  (X Y)←XY
000005  W←(⍴X)⍴1               ⍝ WEIGHTS
000006  W1←(3,⍴X)⍴0            ⍝ REQUIRED WORK AREA
000007  W2←(2,K)⍴0             ⍝ REQUIRED WORK AREA
000008  A←(2⍴K)⍴0              ⍝ RESULTS AREA [1]
000009  S←K⍴0                  ⍝ RESULTS AREA [2]
000010  IFAIL←0                ⍝ RESULTS AREA [3]
000011  (A S IFAIL)←E02ADF(⍴X)K K X Y W W1 W2 A S IFAIL
000012  A←A[;K]                ⍝ REQUIRED COLUMN ONLY
000013  I←1
000014  Z←(⍴X)⍴0
000015  X←X XCAP⍳⍴X            ⍝ NAG 'NORMALISATION'
000016  NEXTL←((⍴X)⍴NEXT),0
000017 NEXT:(P IFAIL)←0
000018  (P IFAIL)←E02AEF K A X[I]P IFAIL
000019  Z[I]←P
000020  →NEXTL[I←I+1]
****** *************************** BOTTOM OF DATA ***************************
```

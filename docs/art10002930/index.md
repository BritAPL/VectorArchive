---
vid: '10002930'
title: Polynomial Curve Fitting
authors:
- J B Douglas
volume: '3'
issue: '4'
page: '117'
transcribed: from page images of VOL.3-NO.4-APRIL-1987.pdf, pages 119–121 (printed 117–119); Claude, 2026-12-29
review: draft
tags:
- mathematics and statistics
queries:
- '`+B←Y⌹A←X∘.*0 1 2 3` is printed with a leading + (Sharp and APL*PLUS idiom for displaying an assigned value).'
status: transcribed
issue_tab: n4-april-1987
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 117](../3/4/VOL.3-NO.4-APRIL-1987.pdf#page=119)*
{ .transcribed }

by J B Douglas
{ .byline }

I refer to Dick Bowman’s and the Editor’s comments *(VECTOR Vol.3, No.1, pp 99-100)* on the different responses of different APL systems to a dyadic use of domino for polynomial curve fitting.

Dick’s remark, that it is ‘interesting’ when the same code applied to the same data gives different results, is certainly valid. But without downplaying the importance of having good algorithmic and numerical procedures (“the code”), I should like to emphasize the other aspect, the data, of what is a perpetual problem. The “perpetual problem” is to devise methods sufficiently robust for appropriate analysis of any data; it is perpetual because whatever method may be devised it is always possible to invent data for which the method will misbehave.

What is often sought is a “… fitted curve … to look nice and smooth …” So let’s graph Dick’s data (see Figure 1). The curious behaviour at odd and even “years” is obvious, and no meaningful smooth curve seems plausible – in particular, a cubic cannot possibly reproduce the marked oscillation of the Y-values at the later “years” X. To obviate readily removable DOMAIN or LIMIT ERROR difficulties, which may arise simply because large numbers like 1995 are raised to high powers in the calculations, subtract 1984 from X. This gives numerically reliable regression coefficients and a smooth fitted curve (see Figure 2) which is basically nonsense when thought of as representing the data. (APL\*PLUS PC is capable of giving an equivalent to this result without having to subtract the 1984.)

A more detailed analysis shows that of the four regression coefficients, only the first, associated with the constant term, is “large” (compared with its standard error) and likely to be meaningful, and that the mean square about the fitted cubic really isn’t much less than that about a constant fitted value.

The numerical results are as follows, with the data first:

```
X:   1  2  3  4  5  6  7  8  9 10 11
Y:  37 36 39 38 41 39 43 38 43 35 42
```

```apl
+B←Y⌹A←X∘.*0 1 2 3
```

returns the regression coefficients

```
34.212   2.040   -0.225   0.00777
```

for which the standard errors are:

```
 5.1     3.5      0.67    0.037;
```

fitted values are calculated from `A+.×B`

Inspecting the data, the graph suggests that two distinct quadratics would represent them well at the years recorded: one quadratic for the odd, and another for the even, years. This fitting can be achieved by replacing the matrix A by the matrix C; both are shown below.

```
         A                          C

1    1    1    1         1    1    1    0    0
1    2    4    8         1    0    0    2    4
1    3    9   27         1    3    9    0    0
1    4   16   64         1    0    0    4   16
...                      ...
1   11  121 1331         1   11  121    0    0
```

Then executing:

```apl
Y⌹C
```

returns five coefficients all of which are large compared with their standard errors, the fit being displayed in Figure 3. (The coefficients and their standard errors are:

```
34.141   2.082  -0.1234   1.632   -0.1507
 0.72    0.29    0.024    0.31     0.029)
```

So in some sense this smoothly, and quite closely, reproduces the data. It leaves uncertain what meaning should be attached to interpolated values – but so do the data.

I believe the principal message to be that one should always look at the data and what any procedure predicts for the data, to see that the question and the answer are reasonable. The ‘misbehaviour’ of domino is minor compared with the mis-specification of a cubic for the representation of the data.

*Figure 1. Bowman’s original data*

![Character plot of Y values, 35 to 45, against the years 1984 to 1996](figure1.jpg)

*Figure 2. Original data with a fitted cubic*

![The same plot with the fitted cubic added as stars, rising from 36 to a level 40](figure2.jpg)

*Figure 3. Original data with a fitted pair of quadratics*

![The same plot with the values of the fitted pair of quadratics added as stars, close to the observed values](figure3.jpg)

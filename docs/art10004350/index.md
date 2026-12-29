---
vid: '10004350'
title: More on “Fast Fibbing”
authors:
- Joseph de Kerf
volume: '3'
issue: '4'
page: '120'
transcribed: from page image of VOL.3-NO.4-APRIL-1987.pdf, page 122 (printed 120); Claude, 2026-12-29
review: draft
tags:
- programming techniques
- performance
status: transcribed
issue_tab: n4-april-1987
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 120](../3/4/VOL.3-NO.4-APRIL-1987.pdf#page=122)*
{ .transcribed }

by Joseph de Kerf
{ .byline }

In a previous issue of VECTOR (see ref 1), John Sullivan compares the Fibonacci function FIB1, based on the recurrence relation:

```apl
    ∇ R←FIB1 N
[1] R←1 1
[2] →(N>⍴R←R,+/¯2↑R)/⎕LC
    ∇
```

with the loop-eliminating Fibonacci function FIB2:

```apl
    ∇ R←FIB2 N
[1] R←⌊0.5+(÷R)×((0.5×1+R)*N)-(0.5×1-R←5*0.5)*N←⍳N
    ∇
```

The defined function FIB2 is based on the well-known golden section formula:

\begin{equation*}
u_n = \frac{1}{\sqrt 5} \left(\frac{1+\sqrt 5}{2}\right)^n - \frac{1}{\sqrt 5} \left(\frac{1-\sqrt 5}{2}\right)^n
\end{equation*}

The second term of the formula is very small, even for lower values of n, and converges to zero. By setting:

\begin{equation*}
u_n = \frac{1}{\sqrt 5} \left(\frac{1+\sqrt 5}{2}\right)^n
\end{equation*}

we get:

| n = | u = |
|---:|---:|
| 1 | 0.7236 |
| 2 | 1.1708 |
| 3 | 1.8944 |
| 4 | 3.0652 |
| 5 | 4.9597 |
| 6 | 8.0249 |
| 7 | 12.9846 |
| 8 | 21.0095 |
| 9 | 33.9941 |
| 10 | 55.0036 |

etc…

Rounding off to integers gives the exact values for the Fibonacci Numbers. This means that we can replace FIB2 by the Fibonacci Function Mark 3:

```apl
    ∇ R←FIB3 N
[1] R←⌊0.5+(÷R)×(0.5×1+R←5*0.5)*⍳N
    ∇
```

Apart from some overhead, the execution of FIB3 versus FIB2 is speeded up by an extra factor of about 2.

This trick is well known in the literature (see e.g. ref 2). So, to the recommendation “Always do the systems analysis before you write the program”, we should add “Consult the literature before you do the systems analysis.”

## References

1. *Fast Fibbing*, by John Sullivan, *VECTOR* 3.1, July 86, pp 113-114
2. *Motivating Arrays in Teaching APL*, by Garth H Foster, *Proc. of 5th International APL Users’ Conference, Toronto, May 1973*, pp 3-1/3-8. Theme: APL applications in Education and Business. Printed by Canadian Printco Ltd., Toronto, 1973.

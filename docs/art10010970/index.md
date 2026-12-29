---
vid: '10010970'
title: 'Prize Competition: Sweeten your Combinations'
authors:
- Derek Wilson
volume: '3'
issue: '4'
page: '114'
transcribed: from page image of VOL.3-NO.4-APRIL-1987.pdf, page 116 (printed 114); Claude, 2026-12-29
review: draft
tags:
- competitions and puzzles
status: transcribed
issue_tab: n4-april-1987
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 114](../3/4/VOL.3-NO.4-APRIL-1987.pdf#page=116)*
{ .transcribed }

by Derek Wilson
{ .byline }

A popular brand of sweets comes in coats of many colours, and is sold in tubes and packs. These are filled at random from the set colours. What is the probability that a tube will be missing one or more colours?

The problem is to write a function which takes a left argument of the number of sweets in a pack and a right argument of the number of colours, and returns a vector of all the probabilities. The first element is the probability that there will be exactly 1 colour in the pack, the next element the probability that there will be exactly 2 colours, and so on. For example, if there were only 5 sweets in a pack and 3 colours available, then the result would be as follows:

```apl
      5 COLOURS 3
0.01234567901 0.3703703704 0.6172839506
```

## Competition rules

- Entries must be in legible English or APL as appropriate and should preferably be machine produced.
- Entrants must declare the type of computer and the version and release level of the APL interpreter on which any functions were written.
- The date and the entrants’ full name and address must appear on each sheet of the entry.
- Entries should be physically separate from other contributions such as letters, and should be clearly marked “Competition Entry”.
- All submissions should be sent to the Editor.
- Members of the B.A.A. committee, activities working group or journal working group are ineligible.
- DOS format diskettes containing APL\*PLUS, IBM or SHARP APL workspaces are acceptable; diskettes will be returned.
- Unless otherwise stated, entrants should submit only one entry. We encourage submission of alternative approaches, but the entrant must indicate clearly which one answer is the entry in the competition.
- Non-members of the B.A.A. are encouraged to enter the competition. If they should win, then part of their prize will comprise free B.A.A. membership for the current year.
- Late competition entries may be accepted if the competition has not yet been judged.

---
vid: '10003140'
title: A Nesting Editor for STSC’s APL*PLUS/PC
authors:
- Olle Evero
volume: '7'
issue: '4'
page: '116'
transcribed: from page images of VOL.7-NO.4-APRIL-1991.pdf, pages 118–120 (printed 116–118); Claude, 2026-12-29
review: draft
tags:
- development practice
- user interfaces
queries:
- 'The contents page of the Technical Section (p.115) calls this “NED: A nesting editor for APL*PLUS/PC”, and the index “NED: A nesting editor”; the title here is the one printed over the article.'
status: transcribed
issue_tab: n4-april-1991
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 116](../7/4/VOL.7-NO.4-APRIL-1991.pdf#page=118)*
{ .transcribed }

by Olle Evero (Evestic AB)
{ .byline }

Though nested variables were first introduced in 2nd generation APL, nested functions had been there all the time. The concept of nesting is actually central to control flow in APL. Typical APL code contains functions calling functions, calling yet other functions - all the activity that is monitored by the State Indicator.

This boxes-within-boxes approach is of course absolutely trivial, almost a natural law of computing. Maybe the triviality accounts for its lack of support in the average APL development platform.

However, do not fear, rescue is at hand... I give you (drum roll, please): `NED`, the Nesting Editor! `NED` is a simple cover to the STSC `⎕EDIT` command, that will help you explore and maintain an application in a natural, ‘nested’ way.

Picture yourself using `⎕EDIT` to browse through the main function of a system, called `MAINMENU`. Suddenly (in the middle of line 13, say), you stop dead in your tracks. Before you is a reference to another function `FOO44`. Of course, you need to know what it contains.

Normally, you would have to exit the editor and start another editing session on `FOO44` to find out. But since you are using `NED`, you just place the cursor over `FOO44` and press ctrl-E (or ctrl-Q). This takes you immediately into `⎕EDIT` with `FOO44`. After finishing browsing `FOO44`, simply place the cursor on an empty space in the function and press ctrl-E once more. This returns you to `MAINMENU`, at the exact spot where you left (line 13, remember?).

Well, there you have the whole idea: navigating the code structure of an application in a fashion similar to the application itself. Here follows the APL:

```apl
    ∇ A NED B;C;D;E;F;G;H;K;N;⎕ELX;⎕WINDOW

[1]     ⍝----------------------------------------------------------------
[2]     ⍝  Nesting Editor for APL objects. Example call: NED 'MAINMENU'
[3]     ⍝  A = ambivalent argument, unassigned at invocation
[4]     ⍝  B = valid APL object name
[5]     ⍝  ⎕IO assumed to be 1                     Olle Evero, Evestic AB
[6]     ⍝----------------------------------------------------------------

[7]      ⎕ELX←'⎕SOUND 140 200⋄→LX' ⍝      beep and exit at error
[8]      ⎕WINDOW← 0 0 24 80 ⍝             set window
[9]      →(2=⎕NC 'A')/L0 ⍝                skip init status string if A exists
[10]     A←B ⋄ →L1 ⍝                      init status string, skip append
[11]  L0:A←B,' ',A ⍝                      append status string if A assigned
[12]  L1: 24 0 1 80 ⎕WPUT 80↑A ⍝          put status string onto status line
[13]     →(0≠⎕NC B)/L15 ⋄ ⎕INBUF 262 70 ,¯1+⎕AV⍳B ⍝ new object changed to fn
[14] L15:⎕EDIT B ⋄ →(0 2 3 =⎕NC B)/LX,L2,L3 ⍝ edit and branch acc to type
[15]  L2:C←⍎B ⋄ C←(¯2↑ 1 1 ,⍴C)⍴C ⋄ →L4 ⍝      if variable,make matrix
[16]  L3:C←⎕CR B ⍝                             if function,canonize
[17]  L4:D←1+(⎕PEEK 191 192),256⊥⎕PEEK 194 193 ⍝ last cursor pos in ⎕EDIT
[18]     D[1]←D[1]-6×⎕PEEK 179 ⍝                   subtract 6 if line numbers
[19]     N←¯1++/D[2 3] ⍝                           calculate row in object
[20]     →(N>1↑⍴C)/LX ⍝                            if out of bounds, exit
[21]     E←'∆_ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789' ⍝ char candidates
[22]     E←E,'abcdefghijklmnopqrstuvwxyz⍙' ⍝          for APL name
[23]     F←C[N;] ⋄ G←F∊E ⍝  produce row, and bit vector of char candidates
[24]     K←(3=⎕NC B)∧~(F[1]='⍝')∨':'=1↑(~G)/F ⍝ nonlabel,noncomment rows in fn
[25]     G←(K⍴0),G ⍝ allow for indentation of nonlabel,noncomment fun rows
[26]     H←K↓(⌽∧\⌽D[1]↑G),1↓∧\(¯1+D[1])↓G ⍝ find name string
[27]     H←H/F ⋄ →(0∊⍴H)/LX ⍝               if no name, exit
[28]     A NED H ⍝                          else recursive edit session
[29]     ⎕INBUF(¯1+D[3 2 1])/ 421 420 389 ⍝ buffer cursor moves
[30]     →L1 ⍝                              return to 'old' edit session
[31]  LX: ⍝                                 exit
    ∇
```

## Some Usage Notes:

- `NED` is recursive; you can follow a whole chain of function calls from top to bottom, then return to the top again.
- In the absence of programmable function keys in `⎕EDIT`, `NED` operation is controlled by where the user puts the cursor. If there is a character under the cursor at exit, this character and the adjacent characters will be interpreted as a valid APL name, and a new `⎕EDIT` session on this name will be invoked. If there is no character under the cursor at exit, you will return to the calling environment. This protocol may take some getting used to.
- You can use `NED` to build a system from scratch. After filling your main function with references to subfunctions, just place the cursor on any one of them, press ctrl-E and start coding it. No need to memorize a plethora of names - and it saves typing too!
- Screen line 25 is used to line up the names that are passed to `NED`. Think of this as `⎕SI` raveled, if you will.
- The input buffer (used by `⎕INBUF`) does not normally hold more than 256 characters. This could be a problem if you tend to write functions exceeding 200 lines or so. On the other hand, if you write such huge functions, this may well be the least of your problems...
- `NED` operates on functions and text matrices alike.
- Peeks and pokes are used as indicated in documentation pertaining to the somewhat obsolete version 7.1 of APL\*PLUS/PC. You might want to check their applicability to the version you have got.

At Evestic, we have compiled a library of utilities related to the STSC APL\*PLUS/PC product. The focus is on novel ideas and items otherwise hard to come by. There is guaranteed to be no assembler or locked code, just short stand-alone APL functions. Please drop a line to the following address, if you want more information on this.

> Evestic AB, Attn: Olle Evero<br>
> Frejgatan 6/B-133<br>
> 114 79 Stockholm<br>
> SWEDEN

---

*Ed: This is a super idea, and in most cases it works very well, however there is one interesting snag: if any lines in the edit stack are wrapped by* `⎕EDIT`*, it fails to return to the right place! This is a particular problem if you write functions with lots of local variables, and hence long header lines.*

*Resolution of this little dilemma is left as an exercise for Vector readers ... answers on the back of a postcard please in time for 8.1, and we will print the best in the conference special. Thanks.*

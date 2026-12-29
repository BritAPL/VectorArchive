---
vid: '10001770'
title: Mandelbrot Sets
authors:
- Ray Cannon
volume: '7'
issue: '4'
page: '110'
transcribed: from page images of VOL.7-NO.4-APRIL-1991.pdf, pages 112–116 (printed 110–114); Claude, 2026-12-29
review: draft
tags:
- mathematics and statistics
- graphics
- system interfaces
queries:
- 'Kept as printed: “floating points instructions”, “Julian sets” (p.110); “If boundary has not the same value”, “APL is to slow” (p.111); 30387 and 30397 in the comments of the APL functions, for 80387 (pp.113–114).'
- The APL functions are printed in two columns; they are given here one after another, each left one before its right-hand neighbour.
status: transcribed
issue_tab: n4-april-1991
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 110](../7/4/VOL.7-NO.4-APRIL-1991.pdf#page=112)*
{ .transcribed }

by Ray Cannon
{ .byline }

Let me say first of all, that this article has very little to do with APL. I did write some Mandelbrot code in APL for an IBM PC compatible, but it took too long to calculate even the simplest areas.

The reason it takes so long is that a single image 480 x 480 pixels in size, requires 1,200,000,000 odd floating points instructions.

Question: What is the Mandelbrot set? Answer: It is the set of all the connected Julian sets. (Ask a silly question and...)

OK, think of a number, square it, add the number you originally thought of (2,4,6), square it, add first number again (36,38), square it , add the first number (1444,1446)... Nothing much strange there, the result rapidly rises. Try -1 (-1,1,0,0,-1,1,0...), or zero (0,0,0,0...). All numbers seem to fall into these 2 groups. Either the number shoots off towards infinity, or the result stabilises in a cycle (which may only have one element).

Now try it with complex numbers, plotting each starting point on the complex plane (x/y graph) as either black (cycles) or white (shoots off). The result is a Mandelbrot diagram. (To speed things up, please note that ALL points outside the circle of radius 2 starting at the origin 0,0 are white, so only points INSIDE this circle need be considered.)

Thus the Mandelbrot set can be described via the transformation of z goes to z squared plus c, where c is a complex number.

To produce a picture of part of the Mandelbrot set, follow the following steps:

1. Decide on the number of (pixels) points in your picture (say 480x480) and map these onto a part of the “complex plane” within the region -2.0 to +0.5 on the real (x) axis, and -1.25 to +1.25 on the imaginary (y) axis.
2. Each pixel represents a point within a small section on the complex plane. Loop for each point in turn, taking its co-ordinates as the value for “c”, with a starting value for z of zero.
3. For each “c”, calculate the value of z1 by squaring z and adding c.
4. Reset z to the value of z1 and repeat step 3).
5. Continue doing steps 3) and 4) until either the absolute value of z is greater than 2, or the loop count is greater than an arbitrary value (say 256).
6. Set the colour of the pixel dependent on the loop count. Plot the point in black if it repeated, or reached the maximum value chosen.
7. Go on to the next point.

See the function called `MANDOT` for a specification in APL of steps 3, 4 and 5. (I have written `MANDOT` in a very simple manner which may become apparent later.)

One method of speeding things up is to utilise the fact that large areas in any one picture contain the same value, and as the MANDELBROT set is “connected” there are no “local maxima or minima”. (Please don’t ask me to prove that statement.)

From this it became apparent to me, that if all the points on the boundary of an area have the same value, then all the points within the boundary have the SAME value as the boundary. This can be used in a kind of “binary search” type algorithm.

So, define a square within the area to be mapped, (say 128 x 128 pixels). Calculate the “values” on the boundary, and if they are all the same, fill the complete area with that value.

If boundary has not the same value, divide the square into 4 smaller squares (64 x 64) and repeat the process on each of the smaller squares. Although the process can be repeated until the square is 2x2, due to the overheads involved with this process, squares of about 8 x 8 may not be worth sub-dividing.

This method reduces the number of calculations required in the BLACK area from an X squared to an X times 2 (plus) where X is the size of the square “filled”. (I know the square has 4 sides, not 2, but boundaries between adjacent squares are common and only need to be calculated once.)

As I have said, APL is to slow to do this work in a reasonable length of time. So I wrote my MANDELBROT calculator in C with the MANDOT function written in PC assembler using the floating point maths co-processor.

I did find it useful however, to model the 80387 floating point co-processor assembler code in APL. This let me write and test the basic assembler code within an APL environment. The top level function `MAN` can be compared with the resulting assembler listing.

(NOTE on 80387 maths chip. The 80387 chip works on the principle of a floating stack, and has 8 internal stack registers. Most instructions act between the top of the stack and other stack registers. Programming it is a bit like programming a pocket calculator in “reverse polish notation”.)

The APL listing and the resulting assembler code are shown below.

## Notes on Functions

| Functions | Comment |
|---|---|
| MANDOT | Normal (but very simple) APL |
| MAN | Produces same result as MANDOT, calls FP fns |
| FADD | Floating point FADD machine code instruction simulator |
| FLD | Floating point FLD (load from stack) |
| FLDM | Floating point FLD (load from memory) etc. |

```text
;assembler to do the MANDELBROT calculation. called from C
;C calling syntax  "man(x,y)"
;return mandot value for given U and V values
@CODE      SEGMENT BYTE PUBLIC 'CODE'
MAN      PROC near
      push bp
      mov bp,sp
      fninit             ;clear stack
      xor ax,ax          ;clear AX
;stack constant 4
      fld q[val4]        ;Push 4 into stack                    4
;get x,y u and v from parameter string
      fld q[bp+0c]       ;            stack                   y4
      fld q[bp+04]       ;            stack                  xy4
      fld 1              ;            stack                 vxy4
      fld 1              ;            stack                uvxy4
      xor cx,cx          ;Clear registers
      xor dx,dx
      mov dl,0ff         ;Initialise loop control
      mov bx,1
MLOOP:                   ;Main loop
;;;;;;;;;;;;;;;;;;;;;;;;;;calc y2      stack               uvxy4
      fld 3              ;push y       stack              yuvxy4
      fmul 0,0           ;y2           stack           (y2)uvxy4
;;;;;;;;;;;;;;;;;;;;;;;;;;calc x2
      fld 3              ;push x       stack          x(y2)uvxy4
      fmul 0,0           ;x2           stack       (x2)(y2)uvxy4
      fxch 4             ;exchange     stack       x(y2)uv(x2)y4
;;;;;;;;;;;;;;;;;;;;;;;;;;new Y value calculations
      fadd 0,0           ;calc 2x      stack    (2x)(y2)uv(x2)y4
      fmul 0,5           ;calc 2xy     stack   (2xy)(y2)uv(x2)y4
      fadd 3             ;calc 2xy+v   stack       Y(y2)uv(x2)y4
      fstp 5             ;store new Y  stack        (y2)uv(x2)Y4
;;;;;;;;;;;;;;;;;;;;;;;;;;new X value calculations
      fld 3              ;push x2      stack    (x2)(y2)uv(x2)Y4
      fsub 0,1           ;calc x2-y2   stack (x2-y2)(y2)uv(x2)Y4
      fadd 2             ;calc x2-y2+u stack       X(y2)uv(x2)Y4
      fxch 4             ;store new X  stack       (x2)(y2)uvXY4
;;;;;;;;;;;;;;;;;;;;;;;;;;compare  x2+y2 > 4.0
      faddp 1,0          ;calc y2+x2   stack        (y2+x2)uvXY4
      fcomp 5            ;comp vs 4.0  stack               uvXY4
;;;;;;;;;;;;;;;;;;;;;;;;;;check answer and loop or exit
      fnstsw ax
      and ax,04100
      jz FOUND           ;Found to be 4 or more
      inc bx             ;increment loop control
      cmp bx,dx          ;test against loop max
      JNE CS:MLOOP       ;next loop
;;;;;;;;;;;;;;;;;;;;;;;;;;Not found so return 0
BLACK:
      xor ax,ax
      jmp FIN
;;;;;;;;;;;;;;;;;;;;;;;;;;Found so return count
FOUND:
      xor ax,ax          ;clear return value
      mov AL,BL          ;ignore top byte
FIN:
      mov sp,bp
      pop bp
      ret
```

## APL Functions

```apl
     ∇ FADD ARGS
[1]  ⍝30387 FADD
[2]   ARGS←¯2↑ST[0],ST[ARGS]
[3]   STACK[0]←+/ARGS
[4]   ST←8↑STACK
     ∇

     ∇ FADDP ARGS;RES
[1]  ⍝30387 FADDP
[2]   RES←+/ST[ARGS]
[3]   STACK[ARGS[0]]←RES
[4]   STACK←1↓STACK
[5]   ST←8↑STACK
     ∇

     ∇ FLD MEM
[1]  ⍝ 30387 FLD
[2]   STACK←ST[MEM],STACK
[3]   ST←8↑STACK
     ∇

     ∇ FLDM VAL
[1]  ⍝30387 LOAD FROM MEMORY
[2]   STACK←VAL,STACK
[3]   ST←8↑STACK
     ∇

     ∇ FLDZ
[1]  ⍝30387 FLDZ
[2]   STACK←0,STACK
[3]   ST←8↑STACK
     ∇

     ∇ FMUL ARGS
[1]  ⍝30387 FMUL
[2]   ARGS←¯2↑ST[0],ST[ARGS]
[3]   STACK[0]←×/ARGS
[4]   ST←8↑STACK
     ∇

     ∇ FNINIT
[1]  ⍝30387 FINIT
[2]  ⍝INIT FLOATING POINT
[3]   STACK←⍳0
[4]   ST←8↑STACK
     ∇

     ∇ FSTP ARG
[1]  ⍝30387 FSTP
[2]   STACK[ARG]←STACK[0]
[3]   STACK←1↓STACK
[4]   ST←8↑STACK
     ∇

     ∇ FSTPM NAME
[1]  ⍝30397 FSTP STR TO MEMORY
[2]   ⍎NAME,'←ST[0]'
[3]   STACK←1↓STACK
[4]   ST←8↑STACK
     ∇

     ∇ FSUB ARGS
[1]  ⍝30387 FSUB
[2]   ARGS←¯2↑ST[0],ST[ARGS]
[3]   STACK[0]←-/ARGS
[4]   ST←8↑STACK
     ∇

     ∇ FXCH ARGS
[1]  ⍝30387 FXCH
[2]   STACK[ARGS[0]]←ST[ARGS[1]]
[3]   STACK[ARGS[1]]←ST[ARGS[0]]
[4]   ST←8↑STACK
     ∇
```

```apl
∇ R←U MAN V;MAT;COUNT;ST;STACK
[1]  ⍝SIMULATE ASS MANDELBROT
[2]   R←0
[3]   MAT←0
[4]   COUNT←0
[5]   FNINIT
[6]   FLDM 4
[7]   FLDZ
[8]   FLD 0
[9]   FLDM U
[10]  FLDM V
[11] LP:
[12]  FLD 3
[13]  FMUL 0 0
[14]  FLD 3
[15]  FMUL 0 0
[16]  FXCH 0 4
[17]  FADD 0 0
[18]  FMUL 0 5
[19]  FADD 3
[20]  FSTP 5
[21]  FLD 3
[22]  FSUB 0 1
[23]  FADD 2
[24]  FXCH 0 4
[25]  FADDP 1 0
[26]  FSUB 5
[27]  FSTPM'MAT'
[28]  →(MAT≥0)/FOUND
[29]  COUNT←COUNT+1
[30]  →(COUNT<256)/LP
[31] FOUND:R←COUNT
     ∇
```

```apl
∇ R←V MANDOT U;X;Y;X2;Y2;AL
[1]  ⍝RETURN MBT VALUE FOR U V
[2]  ⍝LONG WINDED LISTING -
[3]  ⍝COMPARE AGAINST MAN
[4]   AL←1
[5]   X←X2←U
[6]   Y←Y2←V
[7]  LP:X2←X2×X
[8]   Y2←Y2×Y
[9]   Y←Y×X
[10]  X←Y
[11]  Y←Y+X
[12]  Y←Y+V
[13]  X←X2
[14]  X←X-Y2
[15]  X←X+U
[16]  X2←X2+Y2
[17]  X2←X2-4
[18]  →(X2≥0)/END
[19]  AL←AL+1
[20]  →(AL>255)/END
[21]  X2←X
[22]  Y2←Y
[23]  →LP
[24] END:R←AL
     ∇
```

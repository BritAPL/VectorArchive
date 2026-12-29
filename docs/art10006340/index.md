---
vid: '10006340'
title: APL Graphics - First Principles
authors:
- Graham Parkhouse
volume: '7'
issue: '4'
page: '83'
transcribed: from page images of VOL.7-NO.4-APRIL-1991.pdf, pages 85–100 (printed 83–98); Claude, 2026-12-29
review: draft
tags:
- graphics
- programming techniques
queries:
- The article is printed as an APL session, commentary and all, and is set here as such, in the printed lines; the pictures interrupt it as in print.
- 'On pp.84 and 88 the right edge of the session is cut off in print. Completed here: “visible in”, “By”, “showing 10”, “showing -10” (p.84); “COOR.”, “HEXAGON” (p.88). Left as printed: the display of HEXAGON, which lacks its last column, and the expression that labels the rows and columns of COOR, which ends at `(⍳6)`.'
- 'Kept as printed: `512.5` for `¯12.5` in the labelled display of COOR (p.88); “layed out”; “funtions”; the function AND listed twice, the first time run on to the end of ADDLINE (p.95); the header of ADDLINE broken by dots over two lines (p.94).'
status: transcribed
issue_tab: n4-april-1991
---

*Transcribed from the printed issue; not yet reviewed. [Read it in the PDF of the issue, page 83](../7/4/VOL.7-NO.4-APRIL-1991.pdf#page=85)*
{ .transcribed }

by Graham Parkhouse (Dept. of Mechanical Engineering, University of Surrey)
{ .byline }

```apl
      ⍝ This is a demonstration of APL and computer graphics, written
interactively with my computer. Text following a six space
indentation is mine: all other text is my computer's response to my
instructions. Some of my text is prefaced by the lamp symbol, ⍝. This
is to indicate that the text following it is commentary and is to be
ignored by my computer.
      ⍝ The function PRINT displays a boolean matrix as a small-scale
bitmap. All the functions used are listed at the end of the article.
      BACKGROUND←10=?120 160⍴10
      PRINT BACKGROUND
```

![A small rectangle of random black dots on white](figure1.jpg)

```apl
      ⍝ BACKGROUND is a 120 by 160 boolean matrix with a sparsity of
10: of the 19200 numbers, 1920 are likely to be 1s, the rest zeros.
      +/,BACKGROUND            ⍝ Count the 1s
1888
      ⍝ Only 32 short: normal for a random process! Had I printed
BACKGROUND as 0s and 1s I would have filled ten pages. This
illustrates the efficiency of displaying information as a bitmap.
Next I am going to explore the bottom right hand corner in more
detail.
      BRHCORNER←¯24 ¯32↑BACKGROUND
      PRINT 10 MAGNIFY BRHCORNER
```

![The bottom right corner magnified: scattered black squares](figure2.jpg)

```apl
      ⍝ These big dots, each of 100 black pixels, are still much
smaller than the space occupied by the character 1. The wedge of
white space pointing up from the bottom of this pattern is visible in
the bottom right hand corner of BACKGROUND.
      ⍝ If I think of BRHCORNER as my picture, then I can use
BACKGROUND as its background by combining both matrices suitably
magnified using ∨.
      PRINT BACKGROUND∨5 MAGNIFY BRHCORNER
```

![Larger black squares superimposed on the random dots](figure3.jpg)

```apl
      ⍝ I am going to choose PICTURE as the array I shall draw on,
and with the help of the function BLOCK I can write on it as well. By
assigning values to appropriate blocks of 'pixels' I can draw a set
of axes onto PICTURE with the following instructions:
      PICTURE←120 160⍴0                  ⍝ Take a clean sheet
      PICTURE[60 61;]←1                  ⍝ Draw the x-axis
      PICTURE[;80 81]←1                  ⍝ Draw the y-axis
      PICTURE[56+⍳8;,1 20∘.+20×0,⍳7]←1   ⍝ Draw ticks on the x-axis
      PICTURE[,1 20∘.+20×0,⍳5;76+⍳8]←1   ⍝ Draw ticks on the y-axis
      ⍴TEN←BLOCK '10'                    ⍝ Block of pixels showing 10
16 16
      ⍴MINUSTEN←BLOCK '-10'              ⍝ Block of pixels showing -10
16 24
      BIGTEN←10 MAGNIFY TEN              ⍝ Magnify TEN
      BIGTEN[10×⍳16;1]←1 ⋄ BIGTEN[;10×⍳16]←1
      PRINT BIGTEN                       ⍝ 16 × 16 pixel array
```

![The characters 10 magnified on a 16 by 16 grid](figure4.jpg)

```apl
      PICTURE[40+⍳16;28+⍳24]←MINUSTEN    ⍝ Numbering x-axis
      PICTURE[40+⍳16;112+⍳16]←TEN
      PICTURE[92+⍳16;85+⍳24]←MINUSTEN    ⍝ Numbering y-axis
      PICTURE[12+⍳16;85+⍳16]←TEN
      PRINT 2 MAGNIFY PICTURE            ⍝ Labeled axes
```

![Axes with ticks, labelled 10 and -10 in each direction](figure5.jpg)

```apl
      AXES←PICTURE                       ⍝ Copy PICTURE for future use
      PICTURE←120 160⍴0                  ⍝ Take a clean sheet
      ⍝ Indexing pixels is low level APL graphics: very useful
sometimes, but rather fiddly. I now wish to draw some lines and
circles onto my PICTURE, which I wish to describe with reference to
my new axis system. I have written some functions that will enable me
to do this quite simply. They need information about my axis system,
and I have chosen the variable WINDOW to hold it. WINDOW is a 2×2
matrix holding:
      3 13⍴' XMIN | XMAX ------+------ YMIN | YMAX '
 XMIN | XMAX
------+------
 YMIN | YMAX
      ⍝ The axes I have drawn correspond to:
      WINDOW←2 2⍴¯20 20 ¯15 15
      ⍝ To register this information I call the function SETTINGS
which echoes the values in WINDOW and the size of PICTURE.
      SETTINGS
 WINDOW =  ¯20 20     ⍴PICTURE =  120 160
           ¯15 15
      ⍝ I am going to draw a solid circle centred on the origin (the
point 0 0) which has diameter 28 and is black (intensity 1).
      ADDCIRCLE 0 0 28 1
      PRINT 2 MAGNIFY AXES≠PICTURE
```

![A solid black circle with the axes reversed out of it](figure6.jpg)

```apl
      ADDCIRCLE ¯5 ¯5 8 0                ⍝ White circle, intensity 0
      PRINT 2 MAGNIFY AXES≠PICTURE
```

![The black circle with a smaller white circle in its lower left quarter](figure7.jpg)

```apl
      ⍝ ADDLINE is a companion to ADDCIRCLE, having six components in
its argument: x1 y1 x2 y2 thickness and intensity.
      ADDLINE ¯15 10 15 ¯10 2 0.5
      ADDLINE 0 20 0 ¯20 3 0.25
      PRINT 2 MAGNIFY AXES≠PICTURE  ⍝ 2 circles overwritten by 2 lines
```

![The two circles overwritten by a grey diagonal line and a paler vertical one](figure8.jpg)

```apl
      ⍝ The last line was clipped by the window. Both ADDCIRCLE and
ADDLINE clip automatically.
      ⍝ I am now going to look at the middle of PICTURE magnified so
I can see the pixels clearly.
      PRINT 10 MAGNIFY PICTURE[45+⍳30;60+⍳40]
```

![The middle of the picture magnified, showing the chequered pixel patterns of the two lines](figure9.jpg)

```apl
      ⍝ The intensities of the two lines are 0.5 and 0.25,
corresponding to a half and a quarter of the pixels being black. I
have 65 intensities available to me. The pattern for each is
described by the way the numbers 1 to 64 are distributed in the 8×8
array MASK:
      MASK
 1 33  9 41  3 35 11 43
49 17 57 25 51 19 59 27
13 45  5 37 15 47  7 39
61 29 53 21 63 31 55 23
 4 36 12 44  2 34 10 42
52 20 60 28 50 18 58 26
16 48  8 40 14 46  6 38
64 32 56 24 62 30 54 22
      ⍝ I am going to see what I can achieve by drawing a strip
across the page increasing uniformly in intensity from 0 to 1. First
I shall create a string of 901 intensities.
      INTENSITIES←(0,⍳900)÷900
      (5↑INTENSITIES),¯5↑INTENSITIES
0 0.001111 0.002222 0.003333 0.004444 0.9956 0.9967 0.9978 0.9989 1
      ⍝ Convert them to integers ranging from 0 to 64.
      INTENSITIES←⌊0.5+64×INTENSITIES
      (10↑INTENSITIES),¯10↑INTENSITIES
0 0 0 0 0 0 0 0 1 1 63 63 64 64 64 64 64 64 64 64
      ⍝ My strip is going to be made up of 72×901 pixels. BIGMASK is
going to be this size as well, got by repeating MASK both across and
down.
      BIGMASK←72 901⍴⍉901 8⍴⍉MASK
      PRINT 1,BIGMASK≤72 901⍴INTENSITIES
```

![A strip shading from white at the left to black at the right](figure10.jpg)

```apl
      ⍝ Notice the loss of contrast at the dark end. Two problems are
being demonstrated: isolated white pixels on a black ground are less
extensive than isolated black pixels on a white ground, a weakness of
the printing process, but even if this were not so there remains the
problem, or rather the fact, that eyes judge contrast to a different
scale. The printer problem disappears with magnification. The penalty
of magnification is sparsity of information: the same information
takes up more space. Alternatively, intensities can be kept below 0.5
or 0.25 so that black pixels never run into each other.
      INTENSITIES←0.25×(0,⍳900)÷900
      (5↑INTENSITIES),¯5↑INTENSITIES
0 0.0002778 0.0005556 0.0008333 0.001111 0.2489 0.2492 0.2494 0.2497 0.25
      INTENSITIES←⌊0.5+64×INTENSITIES
      (10↑INTENSITIES),¯10↑INTENSITIES
0 0 0 0 0 0 0 0 0 0 16 16 16 16 16 16 16 16 16 16
      PRINT 1,BIGMASK≤72 901⍴INTENSITIES
```

![A strip shading from white to a quarter black](figure11.jpg)

```apl
      ⍝ The pattern within MASK is rather beautiful and leads to a
family of pixel patterns that blend into each other very
harmoniously. A random array of integers between 1 and 64 in BIGMASK
provides a less orderly but equally versatile pattern.
      BIGMASK←?72 901⍴64
      PRINT 1,BIGMASK≤72 901⍴INTENSITIES
```

![The same shading in random dots](figure12.jpg)

```apl
      ⍝ Now I shall move to a higher level, a level above ADDCIRCLE
and ADDLINE, to consider graphical objects described not as
arrangements of pixels but by their geometrical and material
structures. I have chosen to describe each object by 3 items: an
identifier, a co-ordinate array and a component array. HEXAGON is an
example of a graphical object.
      HEXAGON
  HEXAGON   10.83 10.83   0   ¯10.83 ¯10.83  0    1   1   1   1   1
             6.25 ¯6.25 ¯12.5  ¯6.25   6.25 12.5  0   0   0   0   0
             0     0      0     0      0     0    2   2   2   2   2
             1     1      1     1      1     1    0.5 0.5 0.5 0.5 0.
             1     1      1     1      1     1    1   2   3   4   5
                                                  2   3   4   5   6
      ⍝ I shall unpack HEXAGON and explain what it contains.
      ID COOR COMP←HEXAGON
      ⍴¨ID COOR COMP
   5 6  6 6
      ⍝ ID is a scalar enclosing the string 'HEXAGON'. COOR and COMP
are numeric arrays of size 5×6 and 6×6. I shall label their rows and
columns:
      ('' 'x-coor' 'y-coor' 'z-coor' 'h-coor (should be 1)' ''),(⍳6)
                        1     2      3     4      5     6
 x-coor                10.83 10.83   0   ¯10.83 ¯10.83  0
 y-coor                 6.25 ¯6.25  512.5  ¯6.25   6.25 12.5
 z-coor                 0     0      0     0      0     0
 h-coor (should be 1)   1     1      1     1      1     1
                        1     1      1     1      1     1
      ('type' '' 'thickness/dia.' 'intensity' 'end 1' 'end 2'),COMP
 type            1   1   1   1   1   1
                 0   0   0   0   0   0
 thickness/dia.  2   2   2   2   2   2
 intensity       0.5 0.5 0.5 0.5 0.5 0.5
 end 1           1   2   3   4   5   6
 end 2           2   3   4   5   6   1
      ⍝ Two rows are redundant and the h-coor row must always be
filled out with 1s. Type is 0 for circles and 1 for lines. The
numbers in the rows marked ends 1 and 2 refer to the columns of COOR.
HEXAGON appears to be a hexagon having each of its sides 2.0 thick
and dark grey (intensity = 0.5). The hexagon should nearly fill the
current window, so I do not need to change WINDOW. I can draw HEXAGON
using my function DRAW.
      PICTURE←120 160⍴0
      DRAW HEXAGON
      PRINT 2 MAGNIFY AXES∨PICTURE
```

![A grey hexagon drawn on the axes](figure13.jpg)

```apl
      ⍝ I have a set of functions that take graphical objects as
their arguments and return transformed graphical objects as their
results. An important one is AND, which collects the components in
each of the objects of its arguments and presents them as a single
object. First I shall create another object, NODES, which will be 4.0
dia. circles centred on each of the vertices of the hexagon.
      ID←⊂⊂'NODES'
      COMP[1;]←0                    ⍝ Set type to circles
      COMP[3;]←4                    ⍝ Set diameters
      COMP[4;]←0.25                 ⍝ Set intensities
      NODES←ID COOR COMP            ⍝ COOR is not changed
      OBJECT←HEXAGON AND NODES
      OBJECT[1]                     ⍝ Identifier
   HEXAGON  AND    NODES
      OBJECT[2]                     ⍝ Co-ordinates
 10.83 10.83   0   ¯10.83 ¯10.83  0   10.83 10.83   0   ¯10.83 ¯10.83  0
  6.25 ¯6.25 ¯12.5  ¯6.25   6.25 12.5  6.25 ¯6.25 ¯12.5  ¯6.25   6.25 12.5
  0     0      0     0      0     0    0     0      0     0      0     0
  1     1      1     1      1     1    1     1      1     1      1     1
  1     1      1     1      1     1    1     1      1     1      1     1
      OBJECT[3]                     ⍝ Components
 1   1   1   1   1   1   0    0     0     0     0     0
 0   0   0   0   0   0   0    0     0     0     0     0
 2   2   2   2   2   2   4    4     4     4     4     4
 0.5 0.5 0.5 0.5 0.5 0.5 0.25 0.25  0.25  0.25  0.25  0.25
 1   2   3   4   5   6   7    8     9    10    11    12
 2   3   4   5   6   1   8    9    10    11    12     7
      PICTURE←120 160⍴0
      DRAW OBJECT
      PRINT 2 MAGNIFY PICTURE
```

![The hexagon with a pale grey disc at each vertex](figure14.jpg)

```apl
      ⍝ TRANSLATE and ROTATE operate on graphical objects.
      RINGS←OBJECT AND 5.41 0 ¯4 TRANSLATE OBJECT
      PICTURE←120 160⍴0
      DRAW RINGS
      PRINT 2 MAGNIFY AXES∨PICTURE
```

![Two overlapping hexagons with discs at their vertices, on the axes](figure15.jpg)

```apl
      ⍝ Note that it is the object that has been translated, not the
axis system nor the window. The z translation of ¯4 has affected the
z co-ordinates of RINGS but has no effect on what DRAW does. DRAW
uses only the x and y co-ordinates: it draws an orthogonal projection
of the object onto the x-y plane.
      ⍝ Perspective projection can be performed using the function
PROJECT which projects the co-ordinates of its right hand argument
through the point STN onto the x-y plane at the origin. PROJECT
returns a graphical object possessing not just the correct x,y
co-ordinates but also the z co-ordinate of the middle of each
component in the redundant row 2 of its component array. DRAW uses
this row to order the elements before drawing them so that, provided
STN has positive z, elements are drawn from the back of the scene
towards the front. This permits hidden line removal.
      ⍝ Before advancing into 3-D, I want to add realism to my lines
and circles to make them look like cylindrical rods and spheres.
Function HIGHLIT will do this by providing a white reflection roughly
in the middle and slightly in front of each component.
      DRAW PROJECT RINGS AND HIGHLIT RINGS
      PRINT 2 MAGNIFY PICTURE
```

![The two hexagons with highlights, looking like rods and spheres](figure16.jpg)

```apl
      ⍝ I also have a function HALO that puts a thicker white
component just behind each component to blot out some background to
help components stand out.
      PRINT PLAN
```

![Plan of a perspective projection: a square object, the picture plane on the X axis, and the station point on the Z axis, joined by four faint lines](figure17.jpg)

```apl
      ⍝ PLAN is a projection onto the z-x plane and shows a typical
arrangement for a perspective drawing of an object, in this case a
box. The picture plane is always the x-y plane through the origin:
the system cannot entertain any other arrangement. The station point
STN can be located anywhere, but in this instance is on the z-axis.
The corners of the box are projected onto the picture plane by the
four faint lines.
      PRINT PERSPECTIVE
```

![Perspective view of the projection: the box, its image on the picture plane, the axes X, Y and Z, and construction lines from the station point](figure18.jpg)

```apl
      ⍝ PERSPECTIVE is a perspective of the perspective projection
layed out in PLAN, viewed from the isolated point in the bottom right
hand corner of PLAN. There are now eight faint construction lines,
and the window is shown surrounding the drawing.
      ⍝ Much of what I illustrate either includes mathematical
curiosity or demands engineering precision. My APL graphics functions
are my sophisticated tools, while my simple tools are raw APL, which
can help me both at a lower and at a higher level. PERSPECTIVE was
drawn with the help of a little lower level manipulation, and now I
shall draw a latticed deck using the power of raw APL for high level
data definition.
      WINDOW←2 2⍴¯5 20 ¯7.5 7.5
      PICTURE←300 500⍴0
      STN←7.5 15 50
      DRAW PROJECT XYZ AND BOX AND CELL AND HIGHLIT CELL
      PRINT PICTURE
```

![A unit cell of rods and two spheres within the outline of a box, with small X, Y and Z axes](figure19.jpg)

```apl
      ⍝ CELL, which contains 8 lattice members and two nodes, is a
convenient unit cell for a latticed deck. BOX marks the boundary of
the unit cell and XYZ shows the axes. The components of CELL can be
distinguished from the rest by the highlighting.
      ⍝ Before I replicate CELL I shall practise the replication on
BOX. BOX has a top and bottom which is 10 units square. To replicate
it I need to TRANSLATE it by multiples of 10 units in the x and z
directions. In Dyalog APL ⍳ is well suited to helping me do this:
      ⍳2 3 4
 1 1 1  1 1 2  1 1 3  1 1 4
 1 2 1  1 2 2  1 2 3  1 2 4
 1 3 1  1 3 2  1 3 3  1 3 4

 2 1 1  2 1 2  2 1 3  2 1 4
 2 2 1  2 2 2  2 2 3  2 2 4
 2 3 1  2 3 2  2 3 3  2 3 4
      ⍴⍳2 3 4
2 3 4
      ⍝ So ,(10×¯1+⍳6 1 6) will give me 36 translations appropriate
to a 6×6 deck. Applying these to BOX:
      STN←STN×6                ⍝ Stand back 6 times further
      WINDOW←2 2⍴¯15 80 ¯30 10
      PICTURE←400 950⍴0
      DRAW PROJECT XYZ AND ⊃AND/,(10×¯1+⍳6 1 6)TRANSLATE¨⊂BOX
```

![The box outline replicated six by six in perspective](figure20.jpg)

```apl
      ⍝ Repeating this replication on CELL and calling the result OB:
      OB←⊃AND/,(10×¯1+⍳6 1 6)TRANSLATE¨⊂CELL
      ⍝ Translate the deck towards the origin, rotate it 0.25 radians
about the y axis, and translate it back again:
      OB←35 0 35 TRANSLATE 0 0.25 0 ROTATE ¯30 0 ¯35 TRANSLATE OB
      STN←32 2 100
      WINDOW←2 2⍴10 50 ¯7 18
      PICTURE←300 480⍴0
      DRAW PROJECT (HIGHLIT OB) AND OB
      PRINT PICTURE
```

![Close-up of the latticed deck](figure21.jpg)

```apl
      ⍝ This is a close-up of the latticed deck. Much of the
structure has been clipped by WINDOW.
      ⍝ The last facility I want to demonstrate is HAZE. HAZE is a
two row matrix containing z-values in its top row and intensity
factors in its bottom row. Currently HAZE has just one column:
      HAZE
¯100
   1
      ⍝ All intensities of components having z-values greater than
¯100 had their intensities multiplied by 1. If I now define HAZE as:
      HAZE←2 20⍴(¯20+4×⍳20),0.8*⌽0,⍳19
      2 ¯7↑HAZE
36      40      44      48     52    56   60
 0.2621  0.3277  0.4096  0.512  0.64  0.8  1
      PICTURE←300 480⍴0
      DRAW PROJECT (HIGHLIT OB) AND OB
      PRINT PICTURE
```

![The same close-up with the more distant members fading into haze](figure22.jpg)

```apl
      ⍝ Now components further back, with smaller z-values, have had
their intensities reduced more, giving an attractive haziness to the
picture.
      ⍝ All the funtions that have been used in this demonstration
are listed below. They have been run under Dyalog APL Version 6.0 on
a 33 MHz 386 PC with 8 Mb of memory. The original was printed on A4
paper by a Kyocera P-2000 PostScript laser printer, with graphics
mode set to 150 dots per inch.
      )OFF
```

```apl
 ADDCIRCLE CIRCLE;CENTRE;RADIUS;INTENSITY;PANE;BLACK;SIGN;⎕CT
⍝ ADDS A CIRCLE TO THE PICTURE
 CENTRE←CIRCLE[1 2] ⋄ RADIUS INTENSITY←0.5 1×CIRCLE[3 4]
⍝CALCULATE THE PANE FRAMING THE CIRCLE
 PANE←(CENTRE-RADIUS),[1.5]CENTRE+RADIUS
⍝INTERSECT IT WITH APERTURE
 ⎕CT←1E¯12 ⋄ PANE←((APERTURE⌈PANE),APERTURE⌊PANE)[;1 4]
 →(¯1 ¯1≢×-/PANE)/0                            ⍝NO INTERSECTION
 PANE←SIGN×⌊(SIGN←2 2⍴1 ¯1 ¯1 1)×PFX+.×1⍪PANE  ⍝PIXEL LIMITS
 →(∨/0>1 ¯1×-/PANE)/0                          ⍝NO INTERSECTION
⍝ LIST OF PIXEL INDICES
 PANE←,(PANE[1;2]+0,⍳-/PANE[1;])∘.,PANE[2;1]+0,⍳--/PANE[2;]
⍝ LIST OF PIXELS WHOSE CENTRES ARE INSIDE THE CIRCLE
 PANE←(RADIUS≥(+⌿((XFP+.×1⍪⍉↑PANE)-⍉((⍴PANE),2)⍴CENTRE)*2)*0.5)/PANE
 →(0=⍴PANE)/0                                  ⍝ IF NONE, EXIT
⍝ IS INTENSITY 0 OR 1?
 →(~∨/0 1=INTENSITY)/GREY ⋄ PICTURE[PANE]←INTENSITY ⋄ →0
GREY: ⍝ WHICH PIXELS ARE BLACK?
 BLACK←MASK[1+(⊂⍴MASK)|PANE]≤⌊0.5+INTENSITY××/⍴MASK
 PICTURE[BLACK/PANE]←1 ⋄ PICTURE[(~BLACK)/PANE]←0

 ADDLINE LINE;⎕TRAP;A;AB;AP;AT;APTR;B;BLK;C;D;D1;EDGES;I;IND;INTEN...
 ⎕TRAP←⊂3 'E' '→TRAP'                                 ...;L;M;N;PFT;S
⍝ ADDS A LINE TO THE PICTURE
 AB←⍉2 2⍴4↑LINE ⋄ D INTEN←¯2↑LINE ⋄ D÷←XFP[1;3] ⍝ D IN PIXEL UNITS
⍝ TRANSFORM TO P,Q HOMOGENEOUS COORDINATES
 AB←(PFX+.×1⍪AB)⍪1 ⋄ APTR←(PFX+.×1⍪APERTURE)⍪1
⍝ CALCULATE TRANSFORMATION MATRICES PFT AND TFP
 AP←AB,(AB[1 2;1]+1 ¯1×⌽-/AB[1 2;]),1        ⍝P,Q COORDS OF A,B,C
 AT←⍉3 3⍴0 0 1 ⋄ AT[(1 2)(2 3)]←L←(+/(-/AB[1 2;])*2)*0.5  ⍝T,N COORDS
 TFP←⌹PFT←AP+.×⌹AT
⍝ CALCULATE T COORDS OF I/SECN OF EACH LINE EDGE WITH EACH SIDE OF APTR
 APTR←APTR,⌽APTR ⋄ APTR[2;]←APTR[2;1 1 2 2] ⋄ APTR←↓⍉TFP+.×APTR
 EDGES←↓⍉3 4⍴0 0,L,L,(¯1 1 1 ¯1×D÷2),1 1 1 1
 T←(EDGES CROSS¨1⌽EDGES)[2 4]∘.CROSS APTR CROSS¨1⌽APTR
 T←(↑T)[;;1 3] ⋄ T[;;2]←OZ T[;;2]   ⍝OFFSET ZEROS IN 2ND COL.
 T←4 2⍴÷/T ⋄ T←T⍪CS T ⋄ AB←(⌈/0,⌊⌿T),⌊/L,⌈⌿T
 →(0≤-/AB)/0                        ⍝ NO INTERSECTION
⍝ SET UP SATURATION BOMBING GRID
 SC←|2⍴PFT ⋄ A←÷+/SC ⋄ D1←(÷A)-A××/SC ⋄ N←1⌈1+⌈(D-D1)÷A
 B←(D-D1)÷1⌈N-1 ⋄ L←|-/AB ⋄ M←1+⌈L÷A ⋄ A←L÷M-1
 IND←(M,N,3)⍴1 ⋄ IND[;;1]←⍉(N,M)⍴A×0,⍳M-1 ⋄ IND[;;2]←(M,N)⍴B×0,⍳N-1
 IND[;;1]+←1↑AB ⋄ IND[;;2]-←0.5×B×N-1 ⋄ IND←⍉((M×N),3)⍴IND
 →(N>1)/GOON ⋄ IND←((D÷D1)>0.001×M⍴RND←M⌽RND)/IND
GOON:I←↓[1]¯1 0↓IND←⌊0.5+PFT+.×IND ⋄ →CONT
TRAP: ⍝REMOVE THOSE OUTSIDE THE WINDOW
 C←(IND[1;]>0)∧(IND[1;]≤1↑⍴PICTURE)∧(IND[2;]>0)∧IND[2;]≤¯1↑⍴PICTURE
 I←↓[1]¯1 0↓C/IND
CONT:→(0=⍴I)/0      ⍝ NO PIXELS, EXIT
⍝ IS INTENSITY 0 OR 1?
 →(~∨/0 1=INTEN)/GREY ⋄ PICTURE[I]←INTEN ⋄ →0
GREY: ⍝ WHICH PIXELS ARE BLACK?
 BLK←MASK[1+(⊂⍴MASK)|I]≤⌊0.5+INTEN××/⍴MASK
 PICTURE[BLK/I]←1 ⋄ PICTURE[(~BLK)/I]←0
 R←A AND B;COMP
⍝R IS AN OBJECT WHICH CONTAINS THE COMPONENTS OF BOTH A AND B
 A[1]←⊂(↓' ',↑⊃A[1]),⊂'AND' ⋄ B[1]←⊂↓' ',↑⊃B[1]
 COMP←⊃B[3] ⋄ COMP[5 6;]+←¯1↑⍴⊃A[2] ⋄ B[3]←⊂COMP
 R←A,¨B

 R←A AND B;COMP
⍝R IS AN OBJECT WHICH CONTAINS THE COMPONENTS OF BOTH A AND B
 A[1]←⊂(↓' ',↑⊃A[1]),⊂'AND' ⋄ B[1]←⊂↓' ',↑⊃B[1]
 COMP←⊃B[3] ⋄ COMP[5 6;]+←¯1↑⍴⊃A[2] ⋄ B[3]←⊂COMP
 R←A,¨B

 R←BLOCK TEXT
 R←(16,8×⍴,TEXT)⍴2 1 3⍉I̲M̲A̲G̲E̲[C̲H̲A̲R̲⍳,TEXT;;]

 R←A CROSS B
⍝ CALCULATES THE CROSS PRODUCT OF A AND B
 R←((1⌽A)×¯1⌽B)-(¯1⌽A)×1⌽B

 R←CS B
⍝ RETURNS R AS B EXCEPT FOR V. LARGE NOS. WHOSE SIGNS ARE REVERSED
 B←,R←B ⋄ B[(1E12<|B)/⍳⍴B]×←¯1 ⋄ R←(⍴R)⍴B

 DRAW OBJECT;ID;COOR;COMP;C;I;N;ORDER;P;Q
⍝ DRAWS AN X-Y PLANE PROJECTION ONTO THE BOOLEAN PICTURE MATRIX
⍝ IT IS A COVER FUNCTION FOR ADDCIRCLE AND ADDLINE
 SETTINGS
 ID COOR COMP←OBJECT ⋄ ⎕←((⍴ID),1)⍴ID
 ORDER←⍋COMP[2;] ⋄ I←1
LOOP: ⍝ PROCESS NEXT COMPONENT
 N←ORDER[I] ⋄ C←COMP[;N] ⋄ P←÷⌿COOR[2 2⍴1 2 4 4;C[5]]
 →C[1]⌽CIRCLE,LINE
CIRCLE:ADDCIRCLE P,C[3 4] ⋄ →CONT
LINE:Q←÷⌿COOR[2 2⍴1 2 4 4;C[6]]
 ADDLINE P,Q,C[3 4]
CONT:⍞←1↑C[1]⌽'CL' ⋄ →((⍴ORDER)≥I←I+1)/LOOP
 ⎕←''

 R←HIGHLIT OBJECT;ID;COOR;COMP;F;I;CCOOR;CCOMP;LCOOR;LCOMP
⍝ PRODUCES THE HIGHLIGHTS FOR OBJECT
 F←3    ⍝ FACTOR DIA OF OBJECT ÷ DIA OF HIGHLIGHT
 ID COOR COMP←OBJECT
 ID←ID,⊂'HIGHLIGHTED'
⍝ CIRCLES
 I←(0=COMP[1;])/⍳¯1↑⍴COMP
 CCOMP←COMP[;I] ⋄ CCOMP[3;]÷←F ⋄ CCOMP[4;]←0 ⋄ CCOMP[5;]←⍳⍴I
 CCOOR←COOR[;COMP[5;I]]
 CCOOR[⍳3;]+←(3,⍴I)⍴(÷4×3*0.5)×CCOOR[4;]×COMP[3;I]
⍝ LINES
 I←(1=COMP[1;])/⍳¯1↑⍴COMP
 LCOMP←COMP[;I] ⋄ LCOMP[3;]÷←F ⋄ LCOMP[4;]←0
 LCOMP[5 6;]←⍉((⍴I),2)⍴(¯1↑⍴CCOOR)+⍳2×⍴I
 LCOOR←COOR[;,⍉COMP[5 6;I]]
 LCOOR[⍳3;]+←(3,2×⍴I)⍴(÷4×3*0.5)×LCOOR[4;]×,⍉COMP[3 3;I]
⍝ PACKAGE THE RESULT
 R←ID(CCOOR,LCOOR)(CCOMP,LCOMP)

 R←F MAGNIFY A
⍝ MAGNIFIES THE BOOLEAN MATRIX A BY AN INTEGER FACTOR F
 R←(F×⍴A)⍴2 4 1 3⍉(F,F,⍴A)⍴A

 R←MOD A
 R←(+/A*2)*0.5

 R←OZ B
⍝ RETURNS R AS B EXCEPT FOR ITS ZEROS, WHICH GO BACK VERY SMALL
 B←,R←B ⋄ B[(1E¯12>|B)/⍳⍴B]←1E¯12 ⋄ R←(⍴R)⍴B

 R←PROJECT OBJECT;ID;COOR;COMP;C;L;M;I
⍝ PROJECTS THROUGH A STATION POINT,STN,ONTO THE X-Y PLANE
 ID COOR COMP←OBJECT ⋄ ID←ID,⊂'PROJECTED THROUGH ',⍕STN
 COOR[5;]←÷⌿COOR[3 4;]                ⍝ CALC. DISTANCES
⍝ CALCULATE TRANSFORMATION MATRIX
 M←12⍴0 ⋄ M[1 3 6 7 11 12]←(STN,1)[3 1 3 2 4 3]
 M←3 4⍴M ⋄ M[;3]×←¯1
 COOR[1 2 4;]←M+.×COOR[⍳4;]           ⍝ TRANSFORM COOR
⍝ CALCULATE COMPONENT DISTANCES
 C←(0=COMP[1;])/I←⍳¯1↑⍴COMP ⋄ L←(1=COMP[1;])/I
 COMP[2;C]←COOR[5;COMP[5;C]]          ⍝ CIRCLES
 COMP[2;L]←0.5×+⌿COOR[5;COMP[5 6;L]]  ⍝ LINES
⍝ MODIFY THICKNESSES
 COMP[3;]×←STN[3]÷STN[3]-COMP[2;]
⍝ MODIFY INTENSITIES
 COMP[4;]×←(1,HAZE)[2;1++/COMP[2;]∘.>HAZE[1;]]
⍝ PACKAGE THE RESULT
 R←ID COOR COMP

 R←THETA ROTATE OBJECT;ID;COOR;COMP;S;T;MODT
⍝ ROTATES AN OBJECT THROUGH THE PSEUDOVECTOR THETA
 S←3 3⍴7 6 2 3 7 4 5 1 7
 S←(THETA,(-THETA),0)[S]                   ⍝ AUXILIARY MATRIX
 MODT←MOD THETA
 T←(3 3⍴1 0 0 0)+((1○MODT)÷MODT)×S
 T+←0.5×(((1○0.5×MODT)÷0.5×MODT)*2)×S+.×S  ⍝ TRANSFN MATRIX
 ID COOR COMP←OBJECT
 ID←ID,⊂'ROTATED BY ',⍕THETA
 COOR[⍳3;]÷←COOR[3⍴4;]
 COOR[⍳3;]←T+.×COOR[⍳3;]
 R←ID COOR COMP

 R←SETTINGS;M;N;X1;X2;Y1;Y2
⍝ CHECK WINDOW: X2>X1 AND Y2>Y1
 WINDOW←(⌊/WINDOW),[1.5]⌈/WINDOW
⍝ SHOW SETTINGS
 R←'WINDOW ='(⍕WINDOW)
 R,←'   ⍴PICTURE ='(⍕⍴PICTURE)
⍝ CALCULATE TRANSFORMATION MATRICES  XFP AND PFX
 X1 X2 Y1 Y2←,WINDOW ⋄ M N←⍴PICTURE
 XFP←2 3⍴0
 XFP[1;1 3]←¯0.5 1×(X2-X1)÷N
 XFP[2;1 2]←0.5 ¯1×(Y2-Y1)÷M
 XFP[;1]+←X1,Y2
 PFX←¯2 3↑⌹1 0 0⍪XFP
⍝ CALCULATE APERTURE
 APERTURE←WINDOW+(2 2⍴1 ¯1)×⍉2 2⍴0.5×((X2-X1)÷N),(Y2-Y1)÷M

 R←D TRANSLATE OBJECT;ID;COOR;COMP
⍝ TRANSLATES THE OBJECT BY THE 3 COMPONENTS OF D
 ID COOR COMP←OBJECT
 ID←ID,⊂'TRANSLATED BY ',⍕D
 COOR[⍳3;]+←COOR[3⍴4;]×⍉((¯1↑⍴COOR),3)⍴D
 R←ID COOR COMP
```

The PRINT function files its output which may be flushed to the printer by KYOFLUSH.

```apl
 {F}PRINT A;CMD;SIZE;X;Y;⎕IO
⍝ FUNCTION TO PRINT TO KYOCERA P-2000 PRINTER
⍝ IF A IS A MATRIX, IT IS TREATED AS BOOLEAN, AND PRINTED AT 300÷F DPI
⍝ 0 AND 1 REPRESENT WHITE AND BLACK       ⎕IO IS LOCAL AND SET TO ZERO
 ⎕IO←0
 ⍎(0=⎕NC'prt')/'KYOINIT'             ⍝ INITIALISE PRINTER
 ⍎(A≡'')/'prt ⎕FMT''FF''⋄→EXIT'      ⍝ FORM FEED IF A IS EMPTY
 →(2=⍴⍴A)/BOOM ⋄ A←POST_esc¨↓⎕FMT⊃A  ⍝ ESCAPE SPECIAL CHARACTERS
 A←(⊂'NL ('),¨A,¨⊂') show' ⍝ NL FOLLOWED BY EACH LINE IN PARENTHESES
 prt¨⎕FMT¨A ⋄ →EXIT
BOOM:⍎(0=⎕NC'F')/'F←2'     ⍝ SET DEFAULT VALUE OF F AS 2
 A←I2H A                   ⍝ TRANSFORM BOOLEAN TO HEX CHAR MATRIX
 prt(1,⍴CMD)⍴CMD←'/bitmap <',(,A),'> def' ⍝ DEFINE bitmap
 X Y←4 1×⌽⍴A                              ⍝ DIMS OF bitmap
 CMD←⊂'gsave'                             ⍝ BEGIN SCRIPT
 CMD,←⊂'/DEPTH ',(⍕F×Y),' 300 div INCH PITCH add def'
 CMD,←⊂'VPOS DEPTH sub BM lt { FF } if'
 CMD,←⊂'/VPOS VPOS DEPTH sub def'
 CMD,←⊂'LM VPOS translate'
 CMD,←⊂(⍕X F),' mul 300 div INCH'
 CMD,←⊂(⍕Y F),' mul 300 div INCH scale'
 CMD,←⊂(⍕X Y),' 1 [',(⍕X,0 0 ¯1 0 1×Y),'] {bitmap} image'
 CMD,←⊂'grestore'
 CMD,←⊂'NL'
 SIZE←⍴CMD←↑CMD ⋄ CMD←,CMD
 CMD[(CMD='¯')/⍳⍴CMD]←'-'
 prt SIZE⍴CMD
EXIT:→0

 KYOINIT;X;TM;LM;BM;PGHEIGHT;PITCH;FONTSIZE
⍝ INITIALISES KYOCERA P-2000 PRINTER
 'prt'⎕SH'prt'
 prtargs'postscript' '' 'APLPOST.PRN'
 TM←1.1              ⍝ Top margin      (in.)
 LM←1                ⍝ Left margin     (in.)
 BM←1                ⍝ Bottom margin   (in.)
 PGHEIGHT←11.65      ⍝ Page height     (in.)
 PITCH←13            ⍝ Pitch in points (1/72 in.)
 FONTSIZE←11
 X←⊂'/INCH {72 mul} def'
 X,←⊂'/TM ',(⍕TM),' INCH def'
 X,←⊂'/LM ',(⍕LM),' INCH def'
 X,←⊂'/BM ',(⍕BM),' INCH def'
 X,←⊂'/PGHEIGHT ',(⍕PGHEIGHT),' INCH def'
 X,←⊂'/PITCH ',(⍕PITCH),' def'
 X,←⊂'/TOF { /VPOS PGHEIGHT TM sub def LM VPOS moveto} def'
 X,←⊂'/FF { showpage TOF } def'
 X,←⊂'/NL { /VPOS VPOS PITCH sub def'      ⍝ 2 LINE DEFN
 X,←⊂'VPOS BM gt {LM VPOS moveto} { FF } ifelse } def'
 X,←⊂'/APL-2741 findfont ',(⍕FONTSIZE),' scalefont setfont'
 X,←⊂'TOF'
 prt↑X

 KYOFLUSH
⍝ Flush information to printer
 prt 1 2⍴'FF'
 prtoff
 0 0⍴⎕SH'copy c:\dyalog\fonts\apl2741.fnt+aplpost.prn lpt1'

 R←I2H B;SHH;SHR
⍝ Return boolean as hex array, 1 bit per sample.
⍝ N.B. <FF> is white in PostScript!!
 B←0=((1↑⍴B),8×⌈0.125×¯1↑⍴B)↑B ⋄ SHR←(⍴B)÷1 4
 ⍎(0=⎕NC'hex')/'''xutils'' ⎕SH '''''   ⍝ Invoke xutils ap if no hex
 SHH←((1+⍴R←36↓hex B)÷9),9 ⋄ R←SHR⍴(SHH-0 1)↑SHH⍴R

 R←POST_esc R         ⍝ Set each row of text for printing
 ((R∊'()\')/R),⍨¨←'\' ⍝ Escape all of '(', ')', '\'  with '\'
 R←⊃,/R               ⍝ Return simple vector
```

Lower-case functions such as prt and hex come with Dyalog APL. ADDLINE requires a global variable RND. Execute RND←?100⍴1000 before first calling ADDLINE.

For the past five years I have been sponsored by the Venture Research Unit of BP International Ltd, to whom I am most grateful. I also wish to thank the authors of Dyalog APL and many friends within the APL community for their support and encouragement.

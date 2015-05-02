# Introduction

CODE IS AT: [stoner.board.CompactGrid](https://github.com/RJRyV/stoner/blob/master/src/main/scala/stoner/board/CompactGrid.scala).

A go grid is simply an N x N coordinate space (N usually being 9, 13, or 19) where each coordinate is one of three values: EMPTY, WHITE, or BLACK.  

**Side Note**: Any translation in stoner from the 2-D real world to 1-D Arrays will be done column major (fortran like a mofo).  This is because the sgf file format does a (column, row) labelling of coordinates:

![](http://www.red-bean.com/sgf/images/TA2.gif)

So how, dear reader, should we design a data structure to hold all 3^(19x19) ~ 10^170 possible grids?

# Motivation

Our grid representation has to be two things: **small** and **fast**.

## Small

On average each game is a sequence of 250 grids.  By the ko rule each grid has to be distinct from the others in the sequence.  To analyze millions of games, with a significant percentage of the games in RAM, we need our representation to not take too much space.

### Most Efficient Representation

The number of possible grids is 3^361 ~ 2^572.17.  So in pure binary representation the minimum number of bits necessary to accommodate all grids is 573 (with no compression).  Any storage used beyond 573 bits is grizzle. 

## Fast

I got shit to do with my life, I'm not trying to wait on these damn machines to transition from one grid state to the next.  Lookups also have to be fast since each grid will be an "observation" (to use ML parlance) so we need to be able to stack them up quickly for supervised learning.

# Naive Approach

My first thought was: why am I spending my time coming up with efficient grid storing techniques when life is finite.  Then I got distracted watching The Wire re-runs, that show fucking rocks!  After a few episodes I realized the easiest way to store the grid is to flatten the 2-D grid into a 1-D `Array[Byte]` of length 361 (19x19).  Each Byte would store one of three values: EMPTY = 0, WHITE = 1, BLACK = 2.  

How does the naive approach hold up?  

* Time  : fast lookup/setting, single array index.  
* Space : 361 Bytes * 8 bits/Byte = 2888.  This is 5x bigger than the most efficient way.  Our stoner has a headache from all the extra bits in his head. :( 

# "Compact" Approach

After the naive attempt I watched 2 more episodes of The Wire and then I realized: my package is too big for my heroin, I mean bits.  I'm using a 8 bits to hold 1 of 3 possible values.  I only need 2 bits (`b0` & `b1`) for that!

    side   b1  b0
    EMPTY   0   0
    WHITE   0   1
    BLACK   1   0

I'll call each one of those two bit pairs (b1,b0) a "Point".

But there's no direct way to store these 2-bit (low down dirty) points in Scala when the smallest type is a Byte.  Intro to CS book here to the rescue: I can store 16 Points in a single 32-bit Int using bitwise operations (`val POINTS_PER_BUCKET : Int = 16`).  I went with Integers because I read on the web that all arithmetic operations in Java/Scala are done using Ints so no need to waste time casting between Byte and Int.

So a Single Int, which I'll refer to as a "Bucket" (`type Bucket = Int`) holds points as follows (little endian style):

    ...| P1  |  P0
    ...|b4|b3|b1|b0

Then an `Array[Bucket]` can hold enough buckets to store the grid:

    //361 Points
    //+1 for the leftovers than don't all fit
    gridArray : Array[Bucket] = new Array[Bucket](361 / POINTS_PER_BUCKET + 1) 

Evaluating our compact approach:

* Speed : Point getting is an array lookup + 2 bit shifts, Point setting is array lookup + 3 bit operations.
* Space : 32 * (361 / 16 + 1) = 736 bits.  Only 1.3 times bigger than the best.  Stoner is back to kissing the sky :)

# Further Research

1. Only 1.5% of all grid configurations are legal (according to the Rules of Go).  Maybe that could be exploited.

2. A more compact bit representation couldn't hurt, my 2-bit storage can hold 4 possible values, I'm only using 3.

3. Compression.
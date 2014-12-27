# Introduction

A go grid is simply an N x N coordinate space (N usually being 9, 13, or 19) where each coordinate is one of three values: EMPTY, WHITE, or BLACK.  So how, dear reader, should we design a data structure to hold all 3^(19x19) ~ 10^170 possible grids?

# Motivation

Our grid representation has to be two things: **small** and **fast**.

## Small

On average each game is a sequence of 250 grids.  By the ko rule each grid has to be distinct from the others in the sequence.  To analyze millions of games, with a significant percentage of the games in RAM, we need our representation to not take too much space.

### Most Efficient Representation

The number of possible grids is 3^361 ~ 2^572.17.  So in pure binary representation the minimum number of bits necessary to accommodate all grids is 573 (with no compression).  Any storage used beyond 573 bits is grizzle. 

## Fast

I got shit to do with my life, I'm not trying to wait on these damn machines to transition from one grid state to the next.  Lookups also have to be fast since each grid will be an "observation" (to use ML parlance) so we need to be able to stack them up quickly for supervised learning.

# Naive Approach

My first thought was: why am I spending my time coming up with efficient grid storing techniques when life is finite.  Then I got distracted watching The Wire re-runs, that show fucking rocks!  After a few episodes I realized the easiest way to store the grid is using an Array[Byte] of length 361.  Each Byte would store one of three values: EMPTY = 0, WHITE = 1, BLACK = 2.  

How does the naive approach hold up?  

* Speed : fast, single array index.  
* Size : 361 Bytes * 8 bits/Byte = 2888.  5 times bigger than the most efficient way.  Our stoner has a headache...
    
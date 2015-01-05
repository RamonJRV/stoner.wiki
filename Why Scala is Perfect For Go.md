CODE IS AT: [stoner.board.Board](https://github.com/RJRyV/stoner/blob/master/src/main/scala/stoner/board/Board.scala)

The line of code following this very paragraph (you looked didn't you) is exactly why I chose Scala to be stoner's "lingua franca" .  When I first heard of Scala my mind was taken back through dreadful memories in which I, dear reader, was a meek freshman at the bastion of {scientific, engineering} knowledge: MIT.  And during those cold, dark, days they would torture your beloved raconteur with puzzles of recursion and functional programming.  But recently, after several months of inspection and interrogation, I have found beauty in lines of code such as the following:

    def isKo(move : Move) = grids.exists(_ == setStoneWithKill(move))

Motivation
==========
There was a single sentence in a paper that I was reading for fun which caused this whole project to be set in motion (emphasis mine): 

  _"We elect not to encode move constraints beyond the ones created by the simple-ko rule, meaning   constraints stemming from super-ko rules, because they are rare, **harder to detect**,..."[1]_

The first thing that popped in my head was: IT'S NOT HARDER IN SCALA!  In functional programming it would be quite fun & elegant to apply the super-ko rule.

What's the Freakin' Rule?
=========================
The super-ko rule states that no move can cause a position that already existed in the game.  To identify a super-ko means you have to:

1. Construct a temporary representation of the board after the possible move and,
2. Compare that possible state of the board to all previous states to see if they match.  If there is a match that's a super-ko, which is an illegal move.

Functional Like a Mofo
======================
So, how could we implement the two steps enumerated above in a functional (state-less) style?

### 1. Construct a temporary representation

Each board holds a history of board representations from the previous state of play:

    class Board(val transitions : IndexedSeq[StateTransition] = ...
                val boardDimension : BoardDimension = ...) {
    
      val grids = {
        val zero : Grid = (new CompactGrid(boardDimension))
    
        transitions.scanLeft(zero)((g,t) => t match {
                                     case PosFlip(p,s) => g.set(p,s)
                                     case m: Move => setStoneWithKill(m)})
       }
     ...

The Board is constructed with an Indexed Sequence of StateTransitions.  Upon construction Board creates an internal value `grids` which is the result of the `scanLeft` function on the StateTransitions.  `scanLeft` does a fold left but keeps the intermediate values (see fold left explanation below).  

The `g.set` functions just flips the position `p` from any side to side `s`.  `setStoneWithKill` is a whole other story.

The meat of `setStoneWithKill` is the super awesome fold left function:

    val fallenSoldiers = //... a Set of Positions of stones that are dead 
    
    (grids.last /: fallenSoldiers)(_.set(_, EMPTY)).set(move.pos, move.side)

I bet you're asking: "WTF does that do?"  Martin Odersky said the `/:` symbol was supposed to look like a domino falling forward.  `grids.last`, we already know from before, is just the last state representation of the grid (consider `grids.last` to be our zero-th value).  All we have to do is define what it means when a grid falls into fallen soldiers with the following function: `_.set(_,EMPTY)`.  The first `_` is a grid and the second `_` is a fallenSoldier (a Position of a killed stone).  The result of the `set` function is a new grid with the updated state.  That new grid collides into the next domino, I mean Position, and so on until the final grid has no more dominos to fall into and is returned by the fold left.

###2. Compare the possible state

Now all we have to do is compare our possible state of the game to all previous states of the game:

    def isKo(move : Move) = grids.exists(_ == setStoneWithKill(move))

`grids.exists` will search through all of the previous grid states and look for a grid where the predicate is true, namely `_ == setStoneWithKill(move)`, e.g. is a previous grid `_` equal to our possible grid?  I hot-wired `hashCode` for the `Grid` class so it does internal representation equality instead of reference equality.  If there exists a previous grid that matches the possible new grid then it the function returns true as this indicates a super-ko.

Voila
=====
With a couple lines of functional code I was able to do a rather remarkable feat: searching through the history of a game and determining whether or not the past was indeed prologue.

### References

[1] Christopher Clark, Amos Storkey [Teaching Deep Convolutional Neural Networks to Play Go](http://arxiv.org/abs/1412.3409).  2014
The line of code following this very paragraph is exactly why I chose Scala for this research environment (you looked didn't you).  When I first heard of Scala it took me back to terrible memories in which I, dear reader, was a meek freshman at the bastion of {scientific, engineering} knowledge: MIT.  And during those cold, dark, days they would torture your beloved story teller //FIXME with puzzles of recursion and functional programming.  But, after several months of inspection and interrogation I have found beauty in lines such as the following:

    def isKo(move : Move) : Boolean =             
      !grids.find(_ == grids.last.set(move.pos, move.side)).isEmpty

Motivation
----------
There was a single sentence in a single paper that I was reading for fun which caused this whole project to be set in motion (emphasis mine): 

  _"We elect not to encode move constraints beyond the ones created by the simple-ko rule, meaning   constraints stemming from super-ko rules, because they are rare, **harder to detected**,..."[1]_



### References

[1] Christopher Clark, Amos Storkey [Teaching Deep Convolutional Neural Networks to Play Go](http://arxiv.org/abs/1412.3409).  2014
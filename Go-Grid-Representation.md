A go grid is simply an N x N coordinate space (N usually being 9, 13, or 19) where each coordinate is one of three values: EMPTY, WHITE, or BLACK.  So how, dear reader, should we design a data structure to hold all 3^(19x19) ~ 10^170 possible grids?

# Motivation

Our grid representation has to be two things: **small** and **fast**.

## Small

## Fast
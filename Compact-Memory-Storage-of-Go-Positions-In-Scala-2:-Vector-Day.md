## Converting Go Grid Representations to [Apache Spark Vectors](https://spark.apache.org/docs/1.0.0/api/scala/index.html#org.apache.spark.mllib.linalg.Vector)
CODE IS AT: [stoner.board.Grid](https://github.com/RJRyV/stoner/blob/master/src/main/scala/stoner/board/Grid.scala)

A basic extension of the previous compact representation schemes.  Apache Spark's linear algebra library has two vector types: [Dense Vectors](https://spark.apache.org/docs/1.0.0/api/scala/index.html#org.apache.spark.mllib.linalg.DenseVector) and [Sparse Vectors](https://spark.apache.org/docs/1.0.0/api/scala/index.html#org.apache.spark.mllib.linalg.SparseVector).  Since we'll be keeping a crap load of these vectors ("crap load" is a highly technical industry term used by only the most elite computer scientists), we may as well balance between dense and sparse vectors based on which will use the least amount of space.

### Space (the final frontier)

So, what dictates what type of vector we should use?

**Sparse Vectors:**  A dense vector is represented with (i) an integer N (the length of the vector), and (ii) every item within a sparse vector is an (index,value).  Index is usually represented with an integer and value a double.  Any index not inputed into the sparse vector is assumed to return 0.0.

**Dense Vectors:** A dense vector is simply an N length double array.

Therefore, ipso facto demonstratum, all we need is

    size of sparse < size of dense

in order to choose a sparse vector representation over a dense.  If I is the size of integers, D the size of doubles, N the number of non-zero entries, and L the length of the vector:

    I + N (I + D) < L * D

Re-arranging:

    N < (L*D - I) / (I+D)

Plugging in for the size of Go 19x19 boards and scala's numeric type sizes: 

    N < 64

So any game with less than 64 stones on the board should be represented with sparse vectors.
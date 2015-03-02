Here is the meat & potatoes of a functional machine learning research environment.  A means to translate a set of Go games into "features" and "labels" for an ML library to fit and predict on.

Launching The Cluster
---------------------

At a shell command execute the following:

    > cd STONER_HOME ; sbt test ; sbt package
    > spark-shell --master local[*] --jars target/scala-2.10/stoner.jar --driver-memory 4g

This will launch an apache spark with the number of nodes tuned to the number of cores available on the local machine.

Scala Session
-------------

Eventually spark returns control to a Scala REPL.  In the REPL:

    > import stoner.sgfParser.GoGoDParser._
    > val game = getGamesFromSGFFile(GO_GO_D_DIR + "2014/2014-12-17a.sgf").head

This reads in a random sgf game into a [stoner.board.Game](https://github.com/RJRyV/stoner/blob/master/src/main/scala/stoner/board/Game.scala) object.  Now we can translate the game into features and labels:

    > import stoner.translate.GameToData._
    > val labeledPoints = gameToWinnerLabeledPoints(game)

The labels correspond to 1.0 if a Grid representation was produced  by the winner of the game and 0.0 if the Grid representation was produced by the loser (produced: the Grid after the player moved).  See [code documentation](https://github.com/RJRyV/stoner/blob/master/src/main/scala/stoner/translate/GameToData.scala) for details.

To distribute the data to the cluster:

    > val rddLblPnts = sc.parallelize(labeledPoints)

And now you're off to the races!  The data is now ready to be consumed by the [mllib](https://spark.apache.org/docs/latest/mllib-linear-methods.html) of Apache Spark.
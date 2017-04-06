These command line parameters can be used (if someone can figure out how to insert a table that would be great):

-loopDelay <number> : The loop delay in milliseconds in the foreground game (the one with the graphical screen). This should normally be set to 40, but you can set to smaller to have to game go faster or slower if you are having trouble getting your AIPlayer implementation keep up.

-leaderBoard <file name> : The leader board file. This is not required.

-headLess : Set this parameter to run without the graphical user interface. This may or may not be that useful.

-autoPlay : Let one of the AIPlayer implementations do the job instead of you playing with the keys yourself.

-nBackgroundPlayers <number> : This is the number of concurrent background players to use. As soon as a player has finished a game it will start a new one and play as long as the foreground game is still running.

-aiPlayerClassName <class name> : This has to be the full package path to the class. If you specify auto play but no -aiPlayerClassName the class "edu.ucsb.cs56.projects.games.pacman.AIPlayerNull" will be used. This implementation doesn't do anything.

-aiModelTrainerClassName <class name> : This has to be the full package path to the class. If you don't specify a class the class "edu.ucsb.cs56.projects.games.pacman.AIModelTrainerNull" will be used. This one doesn't do anything. 

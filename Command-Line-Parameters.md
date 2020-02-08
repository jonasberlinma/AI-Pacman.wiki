Command line parameters for the three different components of the system:

These command line parameters can be used for the main game:

|Parameter|Use|
|-|-|
|-loopDelay \<number\> |The loop delay in milliseconds in the foreground game (the one with the graphical screen). This should normally be set to 40, but you can set to smaller to have to game go faster or slower if you are having trouble getting your AIPlayer implementation keep up.|
|-leaderBoard \<file name\>|The leader board file. This is not required.|
|-headLess|Set this parameter to run without the graphical user interface. This may or may not be that useful.|
|-autoPlay|Let one of the AIPlayer implementations do the job instead of you playing with the keys yourself.|
|-nBackgroundPlayers \<number\>|This is the number of concurrent background players to use. As soon as a player has finished a game it will start a new one and play as long as the foreground game is still running.|
|-aiPlayerClassName \<class name\>|This has to be the full package path to the class. If you specify auto play but no -aiPlayerClassName the class "edu.ucsb.cs56.projects.games.pacman.player.AIPlayerNull" will be used. This implementation doesn't do anything.|
|-aiModelTrainerClassName \<class name\>|This has to be the full package path to the class. If you don't specify a class the class "edu.ucsb.cs56.projects.games.pacman.AIModelTrainerNull" will be used. This one doesn't do anything.|
|-aiModelClassName \<class name\>|The class name to use to deserialize models from the ModelTrainingController and to do scoring.|
|-numGhosts \<number\>|The number of ghosts to use in the game. Default is 3.|
|-noStop|Don't exit the whole game once the foreground game ends.|
|-port \<number\>|The port number to open for the UI to connect to.|
|-verbose|Show verbose communications between UI and the game|
|-host \<hostname\>|The host running the RabbitMQ server.|
|-username \<username\>|The user name to use to connect to RabbitMQ.|
|-password \<password\>|The password to use to connect to RabbitMQ.|

These parameters are used for the ModelTrainingController:

|Parameter|Use|
|----|----|
|-aiModelTrainerClassName \<class name\>|The name of the model trainer class to be used.|
|-host \<host\>|The host running the RabbitMQ server.|
|-username \<username\>|The user name to use to connect to RabbitMQ.|
|-password \<password\>|The password to use to connect to RabbitMQ.|

These parameters are used for the UI:
|Parameter|Use|
|---|---|
|-port \<port\>|The port to connect to to retrieve game data to show in the UI.|
|-verbose|Show verbose client to game communication for debugging.|
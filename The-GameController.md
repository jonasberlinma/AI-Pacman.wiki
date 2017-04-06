The GameController![GameController](https://github.com/jonasberlinma/AI-Pacman/blob/master/GameController.PNG) is responsible for controlling all games that go on as well as loading and starting the AITrainer. It

* Sets up the completed game event queue
* Loads and starts the AITrainer based on the command line parameter specifying the class name of the trainer.
* Loads and starts the foreground AIGame
* The foreground AIGame in turn
     * Loads the board and the graphics rendered
     * Loads the specified AIPlayer
     * Configures the event queue between the board and the AIPlayer
* The GameController then starts the foreground game
* Creates a number of threads based on command line parameters
* For each thread loads and starts a background AIGame
     * The background AIGame in turn
          * Loads the board
          * Loads the specified AIPlayer
          * Configures the event queue between the board and the AIPlayer
     * Start the background AIGame
* Waits for any background AIGame to complete
* For completed games report the result to the AITrainer through the completed games event queue
* Keeps all the threads busy as long as the foreground game is running
* Does a "clean" shutdown



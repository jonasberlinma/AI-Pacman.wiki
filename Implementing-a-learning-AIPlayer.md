To implement a learning AIPlayer (one that learns on the fly from the background games) you have to implement three classes [AIPlayer](https://github.com/jonasberlinma/AI-Pacman/blob/master/src/main/java/edu/ucsb/cs56/projects/games/pacman/AIPlayer.java) to play the game using a trained model, [AIModelTrainer](https://github.com/jonasberlinma/AI-Pacman/blob/master/src/main/java/edu/ucsb/cs56/projects/games/pacman/AIModelTrainer.java) to train the model, and [AIModel](https://github.com/jonasberlinma/AI-Pacman/blob/master/src/main/java/edu/ucsb/cs56/projects/games/pacman/AIModel.java) to hold the model object so it can be passed around the system. 

When you run a number of background games to learn from there will be a number of concurrent AIPlayers, but there is only one AIModelTrainer, which receives the game results from the background models and uses the info to train a new model. Every time a game finished, the method

`protected abstract void gameCompleteEvent(Vector<DataEvent> gameEventLog)`

on the trainer gets called. When the trainer is happy with the model it can call the method

`protected void setNewModel(AIModel newModel)`

to tell the [GameController](https://github.com/jonasberlinma/AI-Pacman/blob/master/src/main/java/edu/ucsb/cs56/projects/games/pacman/GameController.java) to start using the new model both for background games and for the foreground game.

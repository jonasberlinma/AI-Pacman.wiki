To play a game which doesn't learn, but just uses a set of predetermined rules you can just implement a AIPlayer. Do to this subclass [AIPlayer](https://github.com/jonasberlinma/AI-Pacman/blob/master/src/main/java/edu/ucsb/cs56/projects/games/pacman/AIPlayer.java) and implement the required method dataEvent. Every time something happens in the game you get a callback to this method. The signature is:

`	protected abstract void dataEvent(Grid grid, DataEvent dataEvent);`

Take a look at the [DataEvent](https://github.com/jonasberlinma/AI-Pacman/blob/master/src/main/java/edu/ucsb/cs56/projects/games/pacman/DataEvent.java) and notice that it has different event types depending on what happened. This is probably your first level of switch in an implementation. The 
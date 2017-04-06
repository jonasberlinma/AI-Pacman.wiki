To control the game the AIPlayer has to call the function

`protected void pressKey(int key)`

to press keys, just like you would on the keyboard. The argument has to be one of awt defined keys for example:

`pressKey(KeyEvent.VK_S); // To start the game in single user mode`

`pressKey(KeyEvent.VK_LEFT); // To go left`

`pressKey(KeyEvent.VK_DOWN); // To go down`

`pressKey(KeyEvent.VK_RIGHT); // To go up`

`pressKey(KeyEvent.VK_UP); // To go down`

Check out the [AIPlayerRandom](https://github.com/jonasberlinma/AI-Pacman/blob/master/src/main/java/edu/ucsb/cs56/projects/games/pacman/AIPlayerRandom.java) that brilliantly just presses random keys.
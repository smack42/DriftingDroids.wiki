[[back Home|Home]]


## How to run

Java SE Runtime Environment (JRE version 6 or later) is required to run DriftingDroids. You can download Java [here (oracle.com)](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

To start DriftingDroids just doubleclick **start.cmd**.


## Play game

The program starts with the control area on the right side in **Play game** mode.

[[img__dd_play.png|alt=Screenshot of DriftingDroids in Play game mode]]

You can set the positions of robots and goal using these controls:

* **Random robots**  The program places all robots on random board positions.

* **Place robot**  First choose a robot color from the list and then click on the new board position where you want to put this robot. Repeat this for all robots you want to place.

* **Random goal**  The program selects one of the available goals at random.

* **Place goal**  First click this button and then select one of the available goals on the board by clicking on it.

* **game ID**  The program generates a unique Game ID for each game configuration, which includes the layout of the 4 board tiles and the positions of robots and goal. You can select a Game ID from the list or you can enter (or copy&paste) a Game ID into this text box. You can copy the Game ID of an interesting game problem and save it in a text file or send it to a friend who can run it in her copy of DriftingDroids.

The solver runs in the background whenever you change the starting position (as described above) and presents its results in the lower part of the control area. Use these controls to examine the computed solutions:

* **select solution**  For some game configurations the solver finds more than one optimal solution. This list of solutions is sorted according to the option **prefer solution with minimum / maximum number of robots moved** on the Options tab, i.e. the best solution is on top of the list. By default (if you don't click on this control) the top solution is automatically selected.

* **hint**  Gives a hint: how many moves are in the solution. Click again for a second hint: how many moves and how many moved robots are involved in the solution. Click again for the third hint: how many moves and which robots are moved in the solution.

* **|<<**  Hide all shown moves.

* **<**  Hide last shown move.

* **>**  Show next move.

* **>>|**  Show all moves.



## Prepare board / Options

Here you can arrange the four board tiles and change some program options. The board view on the left side has all goals made visible so that you can recognize the Ricochet Robots board tiles more easily.

[[img__dd_prepare.png|alt=Screenshot of DriftingDroids in Prepare/Options mode]]

The board tiles in DriftingDroids are modeled after the tiles of the original Ricochet Robots board. They are simply named 1, 2, 3, 4 and the two sides of each tile are named A and B. On these photos you can see how arbitrarily these names had been assigned:
[Side A](https://github.com/smack42/DriftingDroids/raw/master/fotos/P1050633_Board_Side_A.jpg), 
[Side B](https://github.com/smack42/DriftingDroids/raw/master/fotos/P1050634_Board_Side_B.jpg).

Click on button **Random tiles** to let the program select a random layout of the four tiles. All four different tiles will be used, they are placed at random positions with a random side (A or B) facing up.

You can arrange the board tiles manually by selecting any entry 1A...4B in each of the four lists. The program imposes no restrictions on the possible combinations of tiles, e.g. you can build a board from four copies of tile 2B if you want to.

Select from the list the **number of robots** that will be present on the board. The first edition of Ricochet Robots had 4 robots (red, green, blue, yellow), while the current third edition of the game includes a 5th robot (silver).

The solver algorithm currently has two options:

* **prefer solution with minimum / maximum number of robots moved** Select **minimum** or **maximum** to let the solver finish the search for all optimal solutions and sort the list of solutions accordingly. (affects list **select solution** on tab **Play game**)

* **allow rebound moves** Some people like to play Ricochet Robots by stricter rules that don't allow a robot to move back the way it came. There have been [some discussions](http://boardgamegeek.com/forum/22741/ricochet-robots/rules) about these rebound moves. Using DriftingDroids one can find that rebound moves make some solutions shorter. (example: game ID `0765+42+2E21BD0F+93` has 24-moves optimal solutions when rebound moves are allowed and 26-moves optimal solutions without rebounds)

Currently there is one GUI option:

* **show color names** When active the goals and robots on the board contain the initial letter of their respective color names. The tooltip text, which is shown when the mouse pointer hovers over a goal or robot, contains the full color name.


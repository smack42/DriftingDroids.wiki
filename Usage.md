[[back Home|Home]]


## How to run

A Java SE Runtime Environment (JRE version 6 or later) is required to run DriftingDroids. You can download Java [here (oracle.com)](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

To start DriftingDroids just doubleclick **start.cmd**.


## Play game

The program starts with the control area on the right side in **Play game** mode.

[[img__dd_play.png|alt=Screenshot of DriftingDroids in Play game mode]]

You can set a game configuration (positions of robots and goal) using these controls:

* `Random robots`  The program places all robots on random board positions.

* `Place robot`  First choose a robot color from the list and then click on the new board position where you want to put this robot. Repeat this for all robots you want to place.

* `Random goal`  The program selects one of the available goals at random.

* `Place goal`  First click this button and then select one of the available goals on the board by clicking on it.

* `game ID`  The program generates a unique Game ID for each game configuration, which includes the layout of the 4 board tiles and the positions of robots and goal. You can select a Game ID from the list or you can enter (or copy&amp;paste) a Game ID into this text box. You can copy the Game ID of an interesting game problem and save it in a text file or send it to a friend who can run it in her copy of DriftingDroids.


The solver runs in the background whenever you change the starting position (as described above) and presents its results in the lower part of the control area. Use the following controls to examine the computed solutions:

* `select solution`  For some game configurations the solver finds more than one optimal solution. This list of solutions is sorted according to the option `choose solution with any / minimum / maximum number of robots moved` on the Options tab, i.e. the &quot;best&quot; solution is on top of the list. By default (if you don&#39;t click on this control) the first solution on this list is selected.

* `hint`  Gives a hint: how many moves are in the solution. Click again to show a second hint: how many moves and how many moved robots are involved in the solution. Click again for the third and last hint: how many moves and which robots are moved in the solution.

* `|&lt;&lt;`  Hide all shown moves.

* `&lt;`  Hide last shown move.

* `&gt;`  Show next move.

* `&gt;&gt;|`  Show all moves.



## Prepare board / Options

*TODO*

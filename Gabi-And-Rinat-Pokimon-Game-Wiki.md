### Welcome to the Ex2 wiki ! , Wreiiten by Gabi and Rinat

# Stat Game Window

Open the jar file **"Ex2.jar"** this jar file need be in same folder with your **data folder** , and with **pokemon picture**.

![Start window](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/INRET.JPG?raw=true)

In this stat-manu you have two write parametes:

1. ID - can be only with 9 numbers 
2. level - can be onlu number in interval [0,23]

**if you dont wrire right the paremters the play bottun is blocked! only right ID , level can unlock play bottun.**

# Stat Game from Console

You can start the game from your console! , Downlode the jar file **"Ex2.jar"** (this jar file need be in same folder with your **data folder** , and with **pokemon picture**) ' after this you can run in cmd from the folder the comment "Java -jar Ex2.jar ID Level" and prees enter.

![console example](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/cmd1.JPG?raw=true)

in the end of the game you see the result in console (and the graph you see in ther prosess) 

![console 2](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/cmd2.JPG?raw=true)

# Game Graph Window

In the game window you can see the Agent speed , value and you can see all pokimon stats.

the game window show the tine left to end the game!

![graf](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/GAME.JPG?raw=true)

# Agents Logic Algortimic

## Add Agent

In the Fiest Second of the game call the founction "Max value". this founction make for all nodes in graph the sum of pokemon value
in the edge around thie node. the founction return Huashmap of <agent,node to start for the egent>.
the node we picked be the nodes with max sum of pokimon value in the edges aroun this node.


## Find Metode

the find Metode make for each agent move thr canculatiom of " who the pokimon that i wont to go to him"

the pokimon  viability  = (pokimon value)/(distance^2)

the diatance cheked in Dikstra Algoritmic.

the agent go to the pokimon withe the max viability  !

## Check Free Pokinon for Agent.

if Agent wont to go to pokimon is "Locked" the pokimon that the ather agents not go to this pokimon

# Gabi and Rinat Score Table

![table](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/table.JPG?raw=true)

# Enjoy the game!




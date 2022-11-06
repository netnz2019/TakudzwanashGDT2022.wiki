# The Brief

## Context
The CAS chess tournament crew was in need of a new way to hold, its annual chess tournament information, instead of holding the information on a whiteboard they requested a program that would hold each tournament's information, information like contestants, winners, second places, and dates.


## About the Game

The CAS Chess tournament application holds the school's chess tournament information, information like the contestants of the tournament, date of the tournament, winner of the tournament, second place winner of the tournament, and the ability to load past tournaments. The application takes this data and saves it as a text file and reads from it and displays it as a GUI. The tournament runs with a row of 4 buttons on each the left and the right side, these 4 buttons on either side split the 8 contestants into 2 groups and that would be considered round 1, getting closer to the middle there are 4 buttons 2 on the right and 2 on the left side this would be considered round 2, in the dead center of the page there are 2 buttons on either side, these buttons are considered the round 3 buttons and are the final round. every button within the game holds are player's name and when a button is pressed the player moves on to the next round so in case moves on to the next button round. 


# Data


## **Inputs** 

The Data for the project is inputted by the Tournament manager, they are required to input 8 contestants' names, the date of the tournament, and name some files at the very end of the program. Most inputs are string inputs and all inputs are stored within the tournament ArrayList during a tournament ready to be saved as a Serialized file.


## **Outputs**
The main output of the program will be the Serialized file, this will not only save and hold past tournament information but also, be read from so future, Tournament managers can view past tournaments. The second output will also be the player's ArrayList this ArrayList hold all the player information, like player positioning on the board, name, and whether or not they've won or not and is later saved and outputted.


## **Data Storage**

During the game: The data will be stored in a Game arraylist.

During the game: The data will also be stored in a Players arraylist.

After A tournament: The data will be stored as a Serialized file.


# Extra "nice to haves"
If I have time the Stakeholder would also like:

* Past Tournament loader.
* Leaderboard
* Ablity to name file
* Dark Mode

# Required Checks

* Contestant Name Inputs
* Date Input
* File Name Input
* Button Pressed
* file loading
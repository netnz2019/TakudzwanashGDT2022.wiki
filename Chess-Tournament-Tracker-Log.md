# Chess Tournament Tracker


## Brief

The CAS chess tournament crew was in need of a new way to hold, its annual chess tournament information, instead of holding the information on a whiteboard they requested a program that would hold each tournament's information, information like contestants, winners, second places, and dates.[Extended Version](https://github.com/netnz2019/TakudzwanashGDT2022/wiki/Brief)


***

# May
## **What I did**

Today, I had a meeting, with Mr. Storr where we talked about me doing, a tournament program for my school, which I agreed later had a meeting with the CAS Chess Tournament Manager, who is now my stakeholder, in this meeting we discussed my brief and other aspects of the program like how it would run. And I began making my Kanban Board.


## Stakeholder Feedback/Meeting

Stakeholder gave me the Go Ahaead to start, the desgin process of the program. and wanted me to include features like loading past matches 
and dark mode. 

![image](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Meetingandbref.png)

***

# June
## **What I did**

I sketched out what the program would look like and how it would function.

![IMG_0619.HEIC](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/IMG_0619_1_3_20resized.jpg)
![IMG_0620.HEIC](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/IMG_0620_20resized.jpg)

## Stakeholder Feedback/Meeting
I showed my stakeholder my sketches to the stakeholder, they liked the design and gave me the go-ahead but before they gave me the green light to start programming they had some feedback, they suggested I add a save button after every round so they would be confident that every round is saved, my stakeholder also suggested I add a past Tourmement button at the start page instead of just at the end of each Tournament. 

## Trialing/Improvements
* add a past Tormement button at the start page
* add a save button after every round

***

# July 27th
## **What I did**

I started coding my project started out with the player class and made all the variables within that class.

## Stakeholder Feedback/Meeting

the stakeholder and I had a meeting on the final features they wanted in the application before I completed the player class variables. The stakeholder requested to have a chess game duration and a feature that holds the number of moves until the player wins. 

Feedback #1

Add chess game duration. 

Feedback #2

Add number of moves till victory variable.

Improvement #1
I Added chess game duration variable player class.

Improvement #2
I Added number of moves till victory variable in the player class.


Testing # 1

All variables caused no errors and were all the right format.

## UPDATE IMAGES
![step1](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Screenshot%202022-07-27%20212913.png)
![step2](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Screenshot%202022-07-27%20213805.png)

***

# July 28th
## **What I did**

I continued coding my project and began coding my Mainclass by adding a function that saves Arraylist into a file.

## Stakeholder Feedback/Meeting

NO MEETING.

Improvement #1
function that saves Arraylist into a file.


Testing # 1

All saving function works without creating errors.

***


# AUG 17 - SEP 11
## **What I did**

I made all the GUI elements of my program now using Netbeans GUI builder. I made the GUI for First Round Frame and the home page. I also 
I started programming the home page, by adding an ArrayList called play and added user inputs of the contestant names into that array list by using a for a loop. After this, I made a serialized file called players where this ArrayList of players would be saved to be accessed by the main game JFrame.

## Stakeholder Feedback/Meeting
I showed the stakeholder what the GUI Looked like, and showed the stakeholder me running the code to save each contestant's name but came across some errors, In this meeting, the stakeholder, requested that instead of a different button for save, the start button could be the save button for when the tournament starts, a stakeholder also suggested each round would be started by next button instead of separate save button on each round. The stakeholder also suggested I put the past game tournament button, on the home screen instead of at the end of each tournament page.

Feedback #1
Instead of a save Button start button could be the save button on home page.

Feedback #2
Next round button could be the save button on each round page.

Feedback #3
Add a past games button on the home screen.

## Trialing/Improvements

Improvement #1
I removed the save button and am now making the start button the Save button the the home screen.

Improvement #2
I removed the save button on each round and made the next round button the save button.

Improvement #3
Added a past games button on the home screen which will just read past files and show the view of past game information.

## UPDATE IMAGES
![image](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Screenshot%202022-08-04%20201813.png)
![home](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Homepage.png)
![page1](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/round1.png)

ERRORS #1
![ERROR](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Error_1.png)


ERRORS #2
![ERROR](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Error_2.png)

ERRORS #3
![ERROR](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Error_3.png)


## Bug Fixes

Bug fix #1
Player Class wasn't set to Serialized so the file couldn't save and that's why I kept getting those errors, but once I changed it the errors went away and the program ran

![ERROR FIX](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Screen%20Shot%202022-09-05%20at%208.26.34%20PM.png)

## KANBAN UPDATE
![idk](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Screenshot%202022-08-04%20201900.png)

***



# SEP 19 - SEP 28
## **What I did**

I was working on the next screen, which shows the winner of the tournament, and I worked on the way that a player would move around in the tournament, I did this by making a player move from position to position when a button is pressed. I also finished making the winner's JFrame page which shows who the winner of the tournament was. I also Worked on reading an ArrayList into a file, so that I could save a file, then when needed read past files into an ArrayList and load those files to be able to view past tournaments.

## Stakeholder Feedback/Meeting

In the meeting, my stakeholder and I discussed changing the way the tournaments ran, My stakeholder found the rounds difficult to understand so she suggested, that maybe having one JFrame as the main JFrame with all the rounds in this one Jframe would work better. I agreed. I also showed my Stakeholder the Jtextfield movement system and she found this confusing and easy to understand and suggested making the Jtextfields into buttons instead of a more simple easier fix.


Feedback #1
The stakeholder believes all the rounds in one JFrame would make it easier for to navigate through the program

Feedback #1
stakeholder was confused about how they'd be able to eliminate players and pick the winner each session round. So button elimination system was suggested.

## Trialing/Improvements

Improvement #1
I followed the stakeholders feedback and made all the rounds into one main jframe.

Improvement #2
I followed my stakeholder's advice and made every Jfieldtext on the main tournament page to Jbuttons instead so that when the stakeholder presses the button it would act as finite state automata. So that, when the button has been pressed the player whose button was pressed, would keep moving forward until they reach the end of the tournament. 


## Update Images
![idk](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/howitworks.jpg)
![stuff](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/newdesign.jpg)
![Jtext](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Jtext.png)

***

# Oct 11 - 24
## **What I did**

I decided to change from having 4 different Jframes to just using Cardlayout so they all on the same jframe form so that it would make it easier to access files and lists from other Classes like player from homeframe.

## Stakeholder Feedback/Meeting

Talked to stakeholder about the change, stakeholder agreed with the change because it made the program flow. 

## Trialing/Improvements

Improvement #1
Changed into CardLayout


## KANBAN UPDATES
![CARD](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_1.png)


I started working on the Card layout stuff making the 1 JFrame form then after that I added Jpanels and named each Jpanel according to what I was using for.

![card'](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_2.png)

I transferred all the stuff from my past Jframes into this new Card layout frame and I transferred all my code and did some testing to see if everything still worked perfectly.

![](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_4.png)


## FINISHED UPDATE IMAGES

![CARD](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_6.png)
![CCARD](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_7.png)

***



# OCT 24 - 31
## **What I did**

I finished Card layout stuff and started, serialized file reading and saving for the main game So that I could finally load past matches by reading a file into an ArrayList.

## Stakeholder Feedback/Meeting

NO MEETTING


## KANBAN UPDATES

![work](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_5.png)


## UPDATE IMAGES

I got the file opening working.

![yyyyy](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/WOOORKK.png)


***

# NOV 1 - 2nd
## **What I did**

## Stakeholder Feedback/Meeting

I showed my Stakeholder how each card on the card layout looked like, she liked how simple it looked and requested that even if a player is pressed that the color of the player's name wether eliminated or moving forward changed. Then I also showed my stakeholder how the past matches page worked and the final look and feel of the program after I implemented her request.

Feedback #1
Button colour changing to red when elimiated.

Feedback #2
Button colour changing to green when moving forward

## Trialing/Improvements

Improvement #1
Button colour changing to red when elimiated.

Button colour changing to green when moving forward

Testing # 1
File opening on past matches.

## UPDATE IMAGES
![update](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/pastmatches.png)

## KANBAN UPDATE
![..](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/KAN.png)
***

# ** Summary:**

The Tools, I used were GitHub, Netbeans, and image resizer. GitHub Desktop made it easy to save my project and decreased the chances of me completely losing my whole project if I were to forget to save it. It also helped me transfer my project from one to device to another, which made it easier to work from anywhere. Netbeans made it easy to make the GUI aspects of my program, GUI that would usually take 2-3 days to make I was able to make in 2-3 hours. I used image resizer to resize the images that I was going to put in my GitHub Wiki page.
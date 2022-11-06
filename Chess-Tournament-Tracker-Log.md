# Chess Tournament Tracker


## Brief

The CAS chess tournament crew were in need of a new way to hold, its annual chess tournament infomation, instead of holding the infomation on a white board they requested a program that would hold each tournament's infomation, information like contestants, winners,second places, dates. [Extended Version](https://github.com/netnz2019/TakudzwanashGDT2022/wiki/Brief)


***

# May
## **What I did**

Today, I had a meating, with Mr Storr where we talked about me doing, a tournament program for my school, I which I agreed and later had a meeting with the CAS Chess Tournamemt Manager, who is now my stakeholder, in this meeting we discussed my brief and other aspects of the program like how it would run. And I began making my Kanban Board.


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
I showed my stakeholder my stetches the stakeholder, they liked the design and gave me the go ahead but before they gave me the green light to start programing they had some feedback, they suggested I add a save button after every round so they would be confident that every round is saved, stakeholder also suggested I add a past Tourmement button at the start page instead of just at the end of each Tourmement. 

## Trialing/Improvements
* add a past Tormement button at the start page
* add a save button after every round

***

# July 27th
## **What I did**

I started coding my project started out with the player class, and made all the variables within that class.

## Stakeholder Feedback/Meeting

Me and the stakeholder had a meeting on the final features they wanted in the application before I completed the player class varibles. The stakeholder requested to have chess game duration, and a feature that holds the number of moves untill player wins. 

Feedback #1

Add chess game duration. 

Feedback #2

Add number of moves till victory veriable.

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

I contiuned coding my project and began coding my Mainclass by adding a function that saves Arraylist into a file.

## Stakeholder Feedback/Meeting

NO MEETING.

Improvement #1
function that saves Arraylist into a file.


Testing # 1

All saving function works without creating errors.

***


# AUG 17 - SEP 11
## **What I did**

I made all the GUI elements of my program now using Netbeans GUI builder. I made the GUI for First Round Frame, and the home page. I also 
I started programming the home page, by adding an arraylist called play and added user inputs of the contestent names into that array list by using a for loop. After this I made a serilized file called players where this arraylist players would be saved to be accessed by the maingame jframe.

## Stakeholder Feedback/Meeting
I showed the stakeholder what the GUI Looked like, and showed the stakeholder me running the code to save each contestants name but came across some errors, In this meeting the stakeholder, requested that instead of a different buttonb for save, start button could be the save button for when the tournament starts, stakeholder also suggested each round would be started by next button instead of separate save button on each round. Stakeholder also suggested I put the past game tournament button, on the home screen instead of at the end of each tournament page.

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
Added a past games button on home screen which will just read past files and show the view past game infomation.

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
Player Class wasn't set to Serilized so the file couldnt save and thats why I kept getting those errors, but once I changed it the errors went away and the program ran

![ERROR FIX](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Screen%20Shot%202022-09-05%20at%208.26.34%20PM.png)

## KANBAN UPDATE
![idk](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Screenshot%202022-08-04%20201900.png)

***



# SEP 19 - SEP 28
## **What I did**

I was working on the next screen, that shows the winner of the tournament, and I worked on the way that a player would move around in the tournament, I did this by making a player move from position to position when a button is pressed. I also finished making the winners jframe page which shows who the winner of the tournament was. I also Worked on reading an arraylist into a file, so that I could save file, then when needed read past files into a arraylist and load those files to be able to view past tournaments.

## Stakeholder Feedback/Meeting

In the meeting, my stakeholder and I discussed changing the way the tournaments ran, My stakeholder found the rounds diffcult to understand so she suggested, that maybe having one Jframe as the main Jframe with all the rounds in this one Jframe would work better. I agreed. I also showed my Stakeholder the Jtextfield movement system and she found this confusing easy to understand and suggested making the Jtextfields into buttons instead a more simple easier fix.


Feedback #1
The stakeholder believes all the rounds in one jframe would make it easier for to navigate through the program

Feedback #1
stakeholder was confused on how they'd be able to elimate players and pick the winner the each session round. So button elimiation system was suggested.

## Trialing/Improvements

Improvement #1
I followed the stakeholders feedback and made all the rounds into one main jframe.

Improvement #2
I followed my stakeholders advice and made every Jfieldtext on the main tournament page to Jbuttons instead so that when the stakeholder presses the button it would act as a finate state autoamata. So that when the button is pressed the player who button was pressed would keep moving forward until they reach the end of the tournament. 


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


I started working on the Cardlayout stuff making the 1 jframe form then after that I added Jpanels and named each Jpanel according to what I was using for.

![card'](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_2.png)

I transfered all the stuff from my past Jframes into this new Cardlayout frame and I transfered all my code and did some testing to see if everything still worked perfectly.

![](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_4.png)


## FINISHED UPDATE IMAGES

![CARD](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_6.png)
![CCARD](https://github.com/netnz2019/TakudzwanashGDT2022/blob/main/Card_7.png)

***



# OCT 24 - 31
## **What I did**

I finished Cardlayout stuff and started, serillized file reading and saving for the main game, So that I could finally load past matches by reading a file into an arraylist.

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

I showed my Stakeholder the how each card on the cardlayout looked like, she liked how simply it looked and requested that even a player is pressed that the colour of the players name wether eliminated or or moving forward changed. Then I also showed my stakeholder how the past matches page worked and the final look and feel of the program after I implemented her request.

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
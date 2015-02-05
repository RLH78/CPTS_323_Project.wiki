This page details all project requirements.

### General Requirements

The application requires two interfaces:
* Graphical User Interface (GUI)
* Command Line Interface

The application requires two game modes: 
* Manual mode 
* Automatic/Game mode 

### Seek and Destroy Missile Launcher Software Requirements

The software must have the following: 

* Video Control 
    * It will display a live video feed from an external camera 
    * It will identify targets through the video feed 

* Missile Control 
    * The software will fire missiles. This will be controlled with a button
    * The missile turret will move with the use of an up, down, right, and left button
    * A reload button will set the number of missiles to fire 

* Target Information 
    * The software will display a list of targets 
    * Target files must be read to obtain the coordinates of targets 
    * The software will display the number of enemies left to destroy 
    * The software will display the remaining number of missiles to be fired 

* Game Mode Operations 
    * A start button will begin a new game 
    * A stop button will stop all automatic mode operations 
    * The software will load games from the game server 
    * The software will keep track of how long each game is played 
    * The software will tweet messages to Twitter when a game is played

* Game Server Communication 
    * The software will communicate with a game server to download game data 
    * The software will communicate with a game server to communicate when a target has been destroyed 
    * The software will report our team name to the game server 
    * The software will tell the game server to begin a new game 

### Additional Requirements 

* The software will load plug-ins using the SadSdk 
* The code will be posted on github 
* Trello will be used to track issues, tasks, and milestones 
* The software must run on Microsoft Windows© 7, 32 bit 
* The software will be written in C# with the .net framework 4.5.1 
* The GUI must be written using the Windows Presentation Foundation (WPF) 

###Hardware Requirements 

This project will require a: 
* Dream Cheeky Thunder Missile Launcher with foam ballistic missiles 
* Web Camera 
* Raspberry Pi with target kit

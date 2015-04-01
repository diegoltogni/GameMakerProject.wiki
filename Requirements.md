# Software Requirements Specification for Game Project
## 1. Introduction
#### 1.1 Purpose

The purpose of this document is to enumerate the requirements needed for building our game "Catch the emojis". The document describes the requirements for all components of the game project. The Software Requirements Specification's document shall directly lead to a feasible design for implementing the system. 

#### 1.2 Intended Audience and Reading Suggestions

This document is intended for the developers, testers, and help documentation writers of the game. Section one and two can be very helpful by anyone that wants a basic overview about the game. System designer shall read the full documents.

#### 1.3 Project Scope

Catch the emojis will be a very easy game to play, which you need to press only one key to play. Our goal is to create a relaxing and exciting game to waste some time playing. The idea is create a game which the concept can be further easily adapted for mobile phones.

#### 1.4 References 
The resources listed below are documents on which this requirements specification is based. Clicking on the link provided will take to the desired website.

* [Game project](https://github.com/diegoltogni/GameMakerProject/wiki/Game-Project-Proposal)
* [Game Maker Studio documentation](http://docs.yoyogames.com)
* [Game requirements IEEE template](http://perceval.gannon.edu/xu001/teaching/shared/sommerville/templates/srs_template.doc)

## 2. Overall Description
#### 2.1 Product Perspective

The game is a new and simple self contained system based on one-touch side-scrolling endless runner games. It is not intend to replace or improve any existing project.

#### 2.2 Product Features

This product is a game aimed for bored people that want to waste some time and relax. We will have a cartoon style main character (a cellphone) flying from the left to the right on the screen, and the emojis are displayed accord to the screen movement. If you catch the happy emoji, something good happens and if it's a sad emoji something bad happens. Once the cellphone battery is dead, the game is over. In other words, after a certain amount of time, the game is over.

There will be a market where the player can buy new emojis, with different effects on the game. For that, he needs to spend the points he accumulated playing.

The game progress is automatically saved on the gamer profile selected and he can spend his points to buy new emojis. The last played profile is loaded when the player starts the game.

#### 2.3 User Classes and Characteristics

This game will have one primary user class, the player. The members of this user class are anyone capable to touch the keyboard and see the screen clearly. There are no other restricts for playing this game. The game is very intuitive, since emojis are images that make reference to human feelings or well known objects.

#### 2.4 Operating Environment

The system requirements for the game will be the same as those requirements for any games created using Game Maker 8.0. This way the game must work properly on a computer with at least Windows XP, 512MB RAM and a 128MB graphic card. 

Since the game will run as an independent executable file, it will not interact with any additional software components or applications, so it doesn't need any additional software installation.

#### 2.5 Design and Implementation Constraints

- Because we are not good at designing interface and art, so our interface will based on images downloaded from the internet.
- We will be responsible for maintaining this game.
- This game will only be avaliable in English, because we don't have time to translate into other language.
- We are limited by the Game Maker Studio features and our short experience with the platform, so maybe we will find difficulties implementing some of the planed features.
- Our time is limited, since we have to deliver the game on the end of the semester. This is another limitation that may result in not delivering of some of the planned features.

#### 2.6 User Documentation

The game will be developed to be very easy to play without need of reading any kind of manual or tutorial. Anyway the game help file will be available in the game GitHub website. 

#### 2.7 Assumptions and Dependencies

- We assume that Game Maker Studio and GitHub will keep being free and reliable tools, once we need both tools to develop the game and manage it.
- We assume that Game Maker Studio tools are able to develop all the features of the game.

## System Features

#### 3.1 Move the character

##### 3.1.1 Description and Priority
The player should easily interact with the character, moving the cellphone vertically on the screen. This is a high priority feature and part of the foundation of the game.

##### 3.1.2 Use case
| UC 01 | Moving the character |
| ------------- |-------------|
| Description: | A player is able to move the cellphone up by pressing the keyboard. He can keep the key pressed to keep raising the cellphone. |
| Precondition: | The player wants to avoid or move towards a emoji. |
| Post-condition: | The cellphone is on the desired position.  |
| Normal Sequence: | <ol><li>The player press the key to move the cellphone up.</li><li>The cellphone goes up.</li><li>The player release the key when the cellphone is on the desired position.</li></ol> |
| Exception: | The character is always in the room. So, he stops to go up if he's on the top of the room. |

##### 3.1.3 Functional Requirements
* REQ-1: The keyboard is working properly.

#### 3.2 Catch the emojis capability

##### 3.2.1 Description and Priority
The player shall be able to touch emojis and activate theirs effects on the game. This is a high priority feature and part of the foundation of the game.

##### 3.2.2 Use case
| UC 02 | Catching the emojis |
| ------------- |-------------|
| Description: | A player is able to move the cellphone towards an emoji and catch it. Different emojis may have different effects. |
| Precondition: | The character is about to touch the emoji. |
| Post-condition: | The emoji disappear from the screen and its effect is activated.  |
| Normal Sequence: | <ol><li>The player move the cellphone towards an emoji.</li><li>The cellphone touches the emoji.</li><li>A sound plays indicating that the collision happened.</li><li>Some visual effect happens indicating that the collision happened.</li><li>The emoji disappear from the screen.</li><li>The emoji's effect is activated.</li></ol> |

##### 3.2.3 Functional Requirements
* REQ-1: The game engine is capable to deal with the collision event.

#### 3.3 Save the profile

##### 3.3.1 Description and Priority
The profile status shall be automatically updated and the player can create another profile from the scratch. This is a medium priority feature and is necessary for the properly implementation of the emoji market.

##### 3.3.2 Use case
| UC 03 | Saving the profile |
| ------------- |-------------|
| Description: | Any progress or modification on the profile status has to be saved, even against the player's will. |
| Precondition: | The player just finished playing a game, or just bought a new emoji. |
| Post-condition: | The player profile was updated. |
| Normal Sequence: | <ol><li>The player finishes a game or buy a new emoji.</li><li>The game progress is saved and there's no way back to the previous profile state.</li></ol> |

##### 3.3.3 Functional Requirements
* REQ-1: The game engine shall be able to save the current profile to a file.

#### 3.4 Load the profile

##### 3.4.1 Description and Priority
The player should be able to switch between the created profiles. This is a medium priority feature and is necessary for the properly implementation of the emoji market.

##### 3.4.2 Use case
| UC 04 | Loading the profile |
| ------------- |-------------|
| Description: | Once the player selects a profile, the profile progress must be loaded. |
| Precondition: | The profile was created. |
| Post-condition: | The profile selected is loaded. |
| Normal Sequence: | <ol><li>All the profiles are displayed to the player.</li><li>The player selects the profile he wants.</li><li>All the information displayed on the screen is updated with the profile's data and progress.</li></ol> |

##### 3.4.3 Functional Requirements
* REQ-1: The game engine shall be able to load the game from a previously saved profile file.

#### 3.5 Buy new emojis to play with

##### 3.5.1 Description and Priority
The player shall be able to spend points and buy new emojis to play with. This is a low priority feature to try to encourage the player to keep playing and challenge him.

##### 3.5.2 Use case
| UC 05 | Buying new emojis |
| ------------- |-------------|
| Description: | The player can buy new emojis to play with, from a market that shows the types of emojis available. |
| Precondition: | The player has enough points to buy the emoji he wants. |
| Post-condition: | The emoji purchased is enabled for the next times he plays. |
| Normal Sequence: | <ol><li>The player selects the market option.</li><li>The player pick the emoji he wants.</li><li>The purchase confirmation is displayed.</li></ol> |
| Exception: | If the player doesn't have money, a warning message is displayed.<br>If the emoji has already been purchased, the buying option is disabled. |

##### 3.5.3 Functional Requirements
* REQ-1: The emoji availability during the game is variable accord to the market purchases.

## 4. External Interface Requirements

#### 4.1 User Interfaces
When the game is started, the last used profile is loaded and three options are displayed to the player. The first option is `Play the game`, the second option is `Emoji market` and the third one is `Change the profile`.

* **Play the game**: The game starts.
* **Emoji market**: It displays the market with the emojis the player can buy, those he already bought and how many points he has.
* **Change the profile**: Displays the profiles available to play with.

#### 4.2 Hardware Interfaces
The game interface includes the computer itself, the screen and the keyboard. The hardware interaction is pretty simple and based on the player pressing one key in the keyboard, the computer process the key pressed signal and displays on the screen the effect of it.

#### 4.3 Software Interfaces
The only software interface that is required for this game will be a Windows Operating System.

#### 4.4 Communication Interfaces
There are no specific communications interface requirements initially since the game doesn't require internet connection. However, the profiles may be , on future versions, linked to facebook or email accounts requiring internet connection.

## 5. Other Non-functional Requirements

#### 5.1 Performance Requirements

* **Fast loading of profiles:** The loading of a profile shall not takes more than 2 seconds.

* **Unnoticeable saving process:** The saving process must be unnoticeable to the player.

#### 5.2 Security Requirements

* **Safe saving file:** The saving file must be safe to don't allow players to modify or delete profiles through this file.

#### 5.3 Software Quality Attributes
    
* **Profile Portability:** Maybe in future versions, the player will be able to connect to your profile using the facebook or email account, making possible connect to your profile in any computer with the game installed and a internet connection.

* **Usability:** Usability absolutely is important for our game. We should let the player easyly understand how to play this game, even without read any kind of manual or tutorial. The game shall be intuitive and easy to play.

## Appendix: Glossary

| Term | Definition
| ---- | ----------
| **Character:** | Refers to the character the player will interact with. In this case, the character is the cellphone flying on the screen.
| **Emoji:** | Are the ideograms or smileys used in electronic messages and Web pages. Originally meaning pictograph, the word emoji literally means "picture" (_e_) + "character" (_moji_). Example: :smiley: 
| **Endless running game:** | Endless or infinite running games are platform games in which the player character is continuously moving forward through a procedurally generated, theoretically endless game world. Game controls are limited to making the character jump, attack, or perform special actions. The object of these games is to get as far as possible before the character dies.
| **Side-scrolling game:** | Is a 2D video game in which the gameplay action is viewed from a side-view camera angle, and the onscreen characters generally move from the left side of the screen to the right to meet an objective.
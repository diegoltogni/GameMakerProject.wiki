# **Software Requirements Specification for GameMakerProject**
## Introduction
1.1 Purpose

The purpose of this document is to enumerate the requirements needed for building our game maker project. The document describes the requirement for all components of the game maker project. The SRS document should directly lead to a feasible design for implementing the system. 

1.2 Document Conventions

In this document, font with italic has higher priority than others.

1.3 Intended Audience and Reading Suggestions

This document is intended for the developers, testers, and help documentation writers of the game maker project.Section one and two should be read by all members of the intended audience. System designer should read the full documents.

1.4 Project Scope

Our goal is to create an easy to play game for teenagers. 
1.5 References 

## Overall Description
2.1 Product Perspective

The system is a new self contained system. It is not intend to replace or improve any existing project. The emoji which is an important element of our game, is from Japan, which is explained in appendix. 

2.2 Product Features

This product is a game aimed for user like teenagers. We will have a cartoon style main character walking from left to the right on the screen, and there are emojis is dropping from the top of the screen. The emojis is divided into two kinds, happy and sad. If you catch the happy emoji, the speed of the character will be slow down. If you catch the sad emoji, the speed of the character will be faster. Once the character has reached the rightmost of the screen, the game is over.

2.3 User Classes and Characteristics

This game will have one primary user class, the player. The members of this user class should be anyone who are capable to use a cell phone, and should be able to touch the screen and see the screen clearly. There are no other restricts for playing this game. 

2.4 Operating Environment

The game should operating on an ARM CPU Android 5.0 phone platform, the user should have at least 100 MB space to install this game, and should have at least 100 MB ram to run this game.

2.5 Design and Implementation Constraints

- Because we are not good at designing interface and art, so our interface will not as beautiful as other professionals.
- We will be responsible for maintaining this game.
- This game will only be avaliable in English, because we don't have time to translate into other language.

2.6 User Documentation

The user help file will be shipped with the game itself. And the game help file will also be available from the game website. 

2.7 Assumptions and Dependencies

- On Android platform, we are using android studio as the develop tools, up to now, I have experienced some small issues with it, but I have fixed it. So we really don't know if there will be any minor issues that we cannot solve. The project will be shipped on time, if we didn't experience any issue with android studio. 

- Since this is our first time developing a game for android platform, we are not sure will there be any technical issues for us. We will try our best to delivery the game.

## System Features

3.1 System Feature 1

3.1.1 Description and Priority

3.1.2 Stimulus/Response Sequences

3.1.3 Functional Requirements

## External Interface Requirements

4.1 User Interfaces

4.2 Hardware Interfaces

4.3 Software Interfaces

4.4 Communication Interfaces

## Other Non-functional Requirements

**5.1 Performance Requirements**

5.1.1 Interface Syncronize

Once the user have touched on the emoji, the emoji should disappear and the speed of main character should slow down, and the score should be updated. 

5.1.2

**5.2 Security Requirements**

**5.3 Software Quality Attributes**
    
5.3.1 Portability

We are designed this game for android platform right now, we will consider using java2objc tools to port it to ios platform.

5.3.2 Usability

Usability absolutely is important for our game. We should let the user easyly understand how to play this game. Our target market is teenagers, so the goal of this is to make user feel the same feeling with fall in love with someone.

## **Appendix A:Glossary**

# Game Project Proposal
## Problem Definition
### Game Definition
- Gabriel is a 17 year old guy and he's very interested in Olivia, a very gorgeous girl from his high school. However he's very shy and usually he speaks with her by text messages through his cellphone. Based on that story, the game consist on a cellphone flying from the left to the right of the screen and the goal is to catch the emojis that appear on the screens. The emojis that the player catches are the emojis that the guy will send to the girl, so the goal is only to pick the emojis that represents good stuff. 
- The player only controls the vertical position of the cellphone and the cellphone is always falling, so the player has to press the key to make the cellphone go up and release to make the cellphone go down. In summary, it is a side-scrolling endless runner game which the player's goal is to catch the good emojis controlling the vertical position of the cellphone using a one-touch system.
- If the player scores enough points, he makes the girl happy and unlocks new emojis to play with. Different emojis required different points and there is a kind of a market where you can spend your points and buy new emojis. For each bad emoji the user catches during the game he loses points and/or time, and the game ends when he has no more time.

### Smaller Problem Definition
- The emojis should appear randomly on the screen.
- Different emojis should affect the game in different ways.
- The background and the emojis should move on the same velocity to give the impression that the cellphone is moving.
- Different levels have different emojis and different required points.

### Targeted Market
- Any kind of people that need some quick entertainment while wait for something. Is designed to be a mobile game, although the free version of Game Maker Studio doesn't allow export a mobile version of the game.

## Features
### Functional
- The game is automatically saved.
- The player can create different profiles.
- There is a market where the player can spend his points to buy new emojis.
- Different emojis have different effects on the game (change the score, change the time, change the velocity, change the gravity, etc).
- The background changes accord to how far you go without lost.

### Non-functional
- The game should be very intuitive without need of any tutorial to play.
- Should be easy to add new emojis to the game.
- Associated sound to good and bad emojis.

## Team Organization
### Team Members
- Diego Leal Togni
- Mengyu Hu

### Responsibilities
- Respect the due date of the deliverables.
- Keep in touch with the team members to schedule meetings to discuss the game development.
- Be proactive and always try to help the other teammates.
- All team members are responsible for the whole game, there is no division of responsibilities.

### Roles
- All the team member are responsible for the game, the roles are the same for each one.

## Communication Polices
### Formal communication
- Quick meetings after the classes to discuss the progress of the project.
- New ideas and improvements are welcome, but they should be reported to the rest of the team before implemented.

### Informal communication
- The team members should keep in touch using whatsapp messenger and email if necessary.
- The GitHub platform can be used too as a communication method.

## Resources
### Tools
- The project will be available online at GitHub. The Git repository hosting service will be used to work in a collaborated way.
- Use git as the version control system.
- Use github as the source hosting site.
- Our game binary maybe will host on website which can be downloaded by user.
- Android Studio and Emulator will be used for testing on virtual environmental for Android Version of this game.
- Xcode and Emulator will be used for testing on virtual environmental for iPhone version of this game.


### Game Engine
- Initially we will use Game Maker Studio as the game engine. Use a game engine that we can develop a mobile platform instead of Windows is under consideration.

### Softwares
- GNU Image Manipulation Program (GIMP) for image editing and creating.
- Initially we will use GameMaker Studio 1.4. We are considering use GameSalad or cocos2d-x to develop for mobile devices.
- GML (Game Maker language) is the programming language used on GameMaker Studio.
- C++ and Lua will be the programming language used if develop on mobile.

### Hardware
- The game will be developed on the lab machines and on a virtual machine on a Mac laptop.
- If we develop for mobile, we will use one iPhone 4S and one Android device to test the game.

## Project Plan and Schedule
- Milestones and Schedules:
[[images/Schedule_DueDates.png]]
[[images/Schedule_DueDates copy.png]]
[[images/Schedule_GanttChart.png]]

|    |Task Name | Duration | Start | Finish |
|----|----------|----------|-------|--------|
| 1 | Iteration #1 | 15 days | Tue 2/16/14 | Tue 3/10/14 |
| 2 | Requirements | 5 days | Tue 2/16/14 | Sat 2/21/14 |
| 3 | Design | 5 days | Sat 2/21/14 | Thu 2/26/14 |
| 4 | Implementation | 8 days | Thu 2/26/14 | Fri 3/6/14 |
| 5 | Test | 4 days | Fri 3/6/14 | Tue 3/10/14 |
| 6 | Iteration #2 | 21 days | Tue 3/10/14 | Tue 3/31/14 |
| 7 | Requirements | 3 days | Tue 3/10/14 | Fri 3/13/14 |
| 8 | Design | 3 days | Fri 3/13/14 | Mon 3/16/14 |
| 9 | Implementation | 10 days | Mon 3/16/14 | Thu 3/26/14 |
| 10 | Test | 5 days | Thu 3/26/14 | Tue 3/31/14 | 
| 11 | Final Iteration | 18 days | Wed 4/1/14 | Sat 4/18/14 |
| 12 | Bug fix and completion | 6 days | Wed 4/1/14 | Mon 4/6/14 |
| 13 | Testing | 4 days | Tue 4/7/14 | Sat 4/11/14 |
| 14 | Documentation completion | 2 days | Sat 4/11/14 | Mon 4/13/14 |
| 15 | Team reports | 3 days | Tue 4/14/14 | Thu 4/16/14 |
| 16 | Individual report | 3 days | Thu 4/16/14 | Sat 4/18/14 | 
- Deliverable and Deadline:
    - March 9th, 2014, Submission and presentation of iteration #1.
    - March 31st, 2014, Submission and presentation of iteration #2.
    - April 18th, 2014, Submission and presentation of final project, include all the documentation and implementation.
- Integration plan:
    - The game will be integrated as it develop, since we will implement the demo on game maker, and it's a proprietary tool.
    - Each team member will have it's own branch and when we merge it to the public branch, if there is any questions, team member will have a meeting and resolve those issues.

## Risk Management Plan
To manage the risks they will be evaluated considering the occurrence possibility (Probability) and the seriousness of the consequence on the project success (Impact). For those variables are assigned values from 0 to 5, being 0 low probability/impact and 5 high probability/impact. Furthermore, we need to indicate the effect on the project, plan how to avoid the risk and how to act if it happens.

| Risk definition | Probability | Impact | Effect | How to avoid | How to deal with |
| --------------- | :----: | :----: | ------ | ------------ | ----------- |
| Get the game project stuck inside a damaged machine | 1 | 5 | We won't be able to proceed the game project | Keep copy of the code in the cloud and in different storage devices | Start the project from the beginning |
| The machine with the project malfunctions | 2 | 3 | We have to change our development machine | check the status of the machine, and avoid using a public machine, use a separate system account for developing| Change the developing machine and fix the machine |
| One of the team members drops the course | 1 | 5 | It may cause the team can't complete the project | Keep in touch with each team member and help team members | Ask instructor for solution or help, if can't find any help, discuss with team members and reconfigure the responsibility of the project |
| One of the team members be unable to work on the project during certain amount of time because any reason | 2 | 5 | It will slow down the process of development | Keep in touch with team members, give help to team members if necessary | Team will have a meeting, and help to finish the work |
| Not enough time to finish the all the features | 3 | 5 | Unable to delivery all the features on time | Follow the schedule on time, keep in touch with team members and watch the development process | Team will have meeting and try to catch up the process |
| Did not find the some expected feature on the game engine | 3 | 4 | Unable to delivery some feature | Before choose game engine, evaluate it carefully | Try to delete some unnecessary features and discuss with team member |
| Accidentally delete the code or make any bad modification and save | 3 | 5 | Time will be wasted, and we have to redo the implementation | Be familiar with git and make use it completely, share experience with team members, backup the code as we develop | Try to revert it use git, if unable to revert it, do try to manually delete it and redo it | 
| Changes on the project design | 5 | 5 | Design is the fundamental part of the project, once the design have changed, we have to redo everything | Think about everything once we have start the implementation, and make the project well organized, so if the design changed, we won't need to start over | Try avoid redo everything, even if we have to add many code, don't touch the code we already have |
| Unable to implement the game features because of the limitation of experience and unfamiliar with tools | 3 | 3 | delivery poor quality product | read the documentation of the tools carefully, seek help from team member or anyone your can ask to get help about the tools | team will peer review the code, and see what can be improved |
| Game lacks balance | 4 | 5 | the game will be not fun enough to attract player | think it first on the design stage, and follow the documentation, don't change it by oneself's flavor | Redo that part and have meets with team members to discuss the solution |  

## Project tracking and quality measurement plan
- We will use branch to manage the process of developing, as branch is the key feature why we choose github.
- Every team member will have a branch, then we will have a test branch. Each team member test on their own branch, then merge it to the test branch, then team member will test the test branch, after all test has past, we will merge it to the master branch.
- Each team member should follow the schedule and if any team member has any problem, he should report to team members.
- Schedule should be tentative and may change as we develop, in case requirements change or other accidents happen. 
- Every team member should report their status of development, to ensure the game can be delivered on time.
- Evaluation from outside the team will be considered.
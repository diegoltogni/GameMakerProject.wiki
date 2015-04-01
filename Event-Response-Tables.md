### Move the character
| Event | System State | Response |
| ----- | ------------ | -------- |
| User presses up arrow key | Character moving down or at the bottom of the screen | Character goes up |
| User releases up arrow key | Character moving up or at the top of the screen | Character goes down |


### Catch the emojis capability

### Save and load profile
### Buy new emojis to play with



| Section | Event | System State | Response |
| --------------- | ---------------- | -------------------- | ----------------- |

| Event 1.1 | User Press Up arrow key | character moving down | character move up with certain speed |
| Event 1.2 | Character collision with emojis | character move to right and emoji move to left | emoji disappear and use get score for collision, 1 for good emoji and -1 for bad emoji |
|Event 1.3 | User press on pause button | the game is playing | game will pause and with a menu include resume button and market button |
| Event 1.3.1 | User press on Market button | System waiting user input for further activity | System enter the market screen |
| Event 1.3.1.1 | User press unlock button on the market screen | System showing the emoji the user can unlock and the gold needed for unlock this emoji | Emoji in the market will be grey and unlock button will change text to unlocked, emoji will appear in the game |
| Event 1.3.2 | User press on resume button | System showing resume and market button, waiting for user input | System go back to the game screen |
| Event 1.4 | user score reached 100 | System showing the game screen and game is playing | User get 1 gold, the status bar will change gold value from 0 to 1 |
| Event 1.5 | User's health status reached 0 | System showing the game screen and game is playing | System pop up "Game Over" text and below is two button, restart button and quit button |
| Event 1.5.1 | User press restart button | System showing gameover screen and restart button quit button, waiting for user input | Game start, goes back to event 1 |
| Event 1.5.2 | User press quit button | System showing gameover screen and restart button quit button, waiting for user input | Game quit, same as event 3 |
| Event 2 | User press change profile button | System showing start screen and waiting for user input | System prompt a dropdown list which shows a list of created user profile and the last one will be called new |
| Event 3 | User press quit button | System showing start screen and waiting for user input | System quit game, program terminate |
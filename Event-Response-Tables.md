### Move the character
| Event | System State | Response |
| ----- | ------------ | -------- |
| Player presses up arrow key | Downward vertical acceleration or character at the bottom of the screen | 1. Changes the vertical direction of the acceleration to up<br>2. Assign a positive value to the vertical speed, if it's zero |
| Player releases up arrow key | Upward vertical acceleration or character at the top of the screen | 1. Changes the vertical direction of the acceleration to down<br>2. Assign a positive value to the vertical speed, if it's zero |
| The character reaches the top of the screen | Positive upward vertical acceleration | 1. Assign zero to the vertical speed<br>2. Assign zero to vertical acceleration |
| The character reaches the bottom of the screen | Positive downward vertical acceleration | 1. Assign zero to the vertical speed<br>2. Assign zero to vertical acceleration |

### Catch the emojis capability
| Event | System State | Response |
| ----- | ------------ | -------- |
| Character touches the emoji | Character moving towards the emoji | 1. The emoji disappear<br>2. A sound plays<br>3. Some visual effect happens<br>4. The emoji disappear from the screen<br>5. The emoji's effect is activated |
| Character avoids the emoji | Character moving away from the emoji | 1. The emoji doesn't touch the character<br>2. The emoji keeps moving, from right to left<br>3. The emoji disappear from the screen |


### Save the profile
| Event | System State | Response |
| ----- | ------------ | -------- |
| The player buys a new emoji | Player is in the emoji market screen | 1. The new emoji is unlocked<br>2. The game progress is saved on the current profile saving file<br>3. The purchase confirmation is displayed. |
| The player finishes to play a game | Game is about to being finished | 1. The score is displayed<br>2. The current score is added to the current profile's score<br>3. The game progress is saved on the current profile saving file |
| The player creates a new profile | The load screen is being displayed | 1. The score is set to zero<br>2. All the emojis at the market are locked<br>3. The user types the name of the new profile<br>4. The new profile is saved to a file |

### Load the profile
| Event | System State | Response |
| ----- | ------------ | -------- |
| The game is initialized | Initializing the system | 1. The last played profile is loaded<br>2. The score is updated accord to the profile<br>3. The emojis available are updated accord to the profile |
| The player selects another profile | The load screen is being displayed | 1. The profile saving file is loaded<br>2. The score is updated accord to the profile<br>3. The emojis available are updated accord to the profile |

### Buy new emojis to play with
| Event | System State | Response |
| ----- | ------------ | -------- |
| The player buys a new emoji | Player is in the emoji market screen | 1. The new emoji is unlocked<br>2. The game progress is saved on the current profile saving file<br>3. The purchase confirmation is displayed |
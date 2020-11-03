This project will be implemented with the following technologies:

JavaScript for game logic,
Anime.js for effects rendering,
webpack to bundle js files.
In addition to the entry file, there will be two scripts involved in this project:

board.js: this script will handle the logic for creating and updating the necessary Anime.js elements and rendering them to the DOM. This script will be responsible for keeping track of the player’s score.
+ MousePos: x and y coordinate of current mouse position
+ Spacebar: state of spacebar, pressed or not pressed
+ Score: adds up scores based on timeliness of keypress
+ Beats: array holding all the beats for the song
+ ActiveBeats: array holding activebeats on the board
+ Time: current time of the song

beat.js: this script will house the constructor functions for the Beat objects. Each Beat will contain the following:
+ StartPos: x and y coordinate indicating the center of the start click area
+ Time: at which point in the audio the beat needs to be pressed
+ Type: if the beat requires a single keypress or a hold
+ Shape: can be a dot, a line, or a curve(circle)
+ Sequence: value will depend on how many preceding beats are active on the board
+ Active(true/false): becomes active when the audio is within +/- 1s of Time

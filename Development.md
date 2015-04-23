# Games Programming Dev Diary

## 02/02/2015  
Welcome to the development diary for my games programming project. I will be splitting the diary uploads between here and my dedicated YouTube channel (https://www.youtube.com/channel/UCJF0ZXkoRkp8r9bGYxAy-WQ), although I've yet to decide on just how I'll decide where to post updates.

### The Idea  
So far, I have a rather rough idea for my game, which will be refined as I progress and become more invested in the project. My basic ideas are:

* Puzzle game
* 2D
* Player has to kill themselves and return to the last checkpoint, the body remains in the level
* Puzzles (such as buttons that need to be weighed down), can be solved by using the previous dead body

After writing that, I realise just how morbid my idea is... oh well.

### After talking to John...
I have now decided that I will use SDL and OpenGL for this project, and need to evaluate whether to use PhysX or Bullet for handling the rigid bodies and collisions. 


## 16/02/2015

There has been little progress so far as I have been focused on setting up the OpenGL project and implementing mouse camera movement. I have had problems getting the camera to move fully in 360 degrees, and will have to calculate the view using SOHCAHTOA.


## 09/03/2015   

I have now implemented mouse camera control, although the mouse does not lock to the centre of the screen. The initial room has also been setup, and now only requires the puzzle elements. My next focus should be to load an .obj file for the player model.

The program at its current stage can be viewed at: https://www.youtube.com/watch?v=vFJT5aqZ8QY&feature=youtu.be

## 16/03/2015

My project files have now been pushed to GitHub so that my changes can be versioned and pulled should I mess up my scene at any stage. Loading an .obj file is proving to be quite difficult, but I will talk to my peers and demonstrators in order to find a solution to my problems. Finally, I have written up a Top-Down design for my project, which will hopefully structure my work process.

## 23/03/2015

After editing a model loader class that was given to me by a peer (due to an error with my own), I have managed to load in an .obj file for the player character. I have attempted to attach the player model movement and rotation to the camera's however, this feature will require more work to implement correctly.

The program at its current stage can be viewed at: https://www.youtube.com/watch?v=F0nJgbsG7-o

## 30/03/2015

In order to better understand how the character should move, and test my logic, the camera has been locked behind the player instead of rotating with the model. The player rotation has now been fixed, although it is occasionally lags, especially when rotated during translation. I discovered that the main error with the rotation, as seen in the last development post, was that the model's centre is not at the origin, and so a translation to the point (-0.6, 0.5, 1.36) before rotating has fixed this issue. I now need to program the character movement so that the player's controls are oriented to the model rotation (i.e. "W" is always forward)

The program at its current stage can be viewed at: https://www.youtube.com/watch?v=8HXt7-kJoHE&

## 06/04/2015

The player oriented movement now works to a sufficient standard, and I currently think that the diagonal movement adds to the dynamics of the game somewhat. In order to work this out, I spent a lot of time doing maths, and dry running the code. The Physx library has also been integrated into my project.

The program at its current stage can be viewed at: https://www.youtube.com/watch?v=r47-wkJYfo0

## 13/04/2015

Due to problems coding the Physx portions of my game and the short amount of time left until the deadline, I have decided to alter my design. The Physx library is still integrated, so I have the possibility of using it if I have time, but it's more important to complete other features.
The new game idea involves an enemy object attempting to catch the player (with programmed AI) and the player's main objective is to keep away from the enemy. I have also realised my neglect of GitHub versioning, instead choosing to keep versions solely on my computer, so I shall start committing my changes as I try to salvage this project.

## 15/04/2015

Now I have a solid grounding of my objectives I have added quite a few features since the last entry. Firstly, an enemy "death cube" model has been added to the scene, which has basic AI to track the player's position and move towards them. Also, a HUD element has been added to the game, presenting a health bar at the top of the screen that moves with the camera. Finally, the game window can be full screened, although that implementation does not work well without stretching the view, and will need refining.

The program at its current stage can be viewed at: https://www.youtube.com/watch?v=g3V6zqMKQIU

## 18/04/2015

The change in idea has greatly increased my focus, as this new game aims to demonstrate many different technical features instead of incredibly in-depth physics, which absorbed much of my time and efforts with little outcome. I have now added textures to each object (excluding the player, as I liked the aesthetic it had), however they are mapped slightly wrong and could do with refining. Another feature that has been added is a backing track is played upon the application opening, which makes the game seem a lot more hectic. I have also programmed some basic collision detection for the player and the death cube, although this is only shown on the console currently.

The program at its current stage can be viewed at: https://www.youtube.com/watch?v=kLj0VT5j01o

## 19/04/2015

New additions to the game includes a menu screen that loads on program start-up; a game timer; and a sound effect that plays when the player is hit by the death cube.

The program at its current stage can be viewed at: https://www.youtube.com/watch?v=Y7wIDOiCn08

## 21/04/2015

At this point, the game now has a game over screen and lose state, along with an animated health bar that scales depending on the player health. I have also added a loading screen between the main menu and game, that can be used to aid level loading.

The program at its current stage can be viewed at: https://www.youtube.com/watch?v=5m7tCF_5O8M

## 22/04/2015

The score is now printed to the game over screen, so that the player has an objective and feels accomplishment (therefore it fits the definition of a game... John). I have now also added an option to play the game in multiplayer mode, with the other player controlling the death cube; I feel that this adds a different difficulty level to the game, as a human enemy can anticipate moves better than the current AI.

The program at its current stage can be viewed at: https://www.youtube.com/watch?v=r0v4tMwOhVA

## 23/04/2015

### Deadline Day!

The time is upon us, and I feel rather happy with what's been achieved after my disastrous problems with Physx. The final few days were a massive crunch of work, but it was all worth it in the end, as I feel much more fluent with OpenGL, and a better programmer overall. 

"The Cube of Death" is a game with a simple concept: Cat and Mouse. Whether played against the AI, or against another player, the game feels well balanced and seems to provide a steady learning curve. My aim was to make a complete game with small scope (given the problems faced early on with a large-scoped idea), that could be played many times over, and I feel that what I have produced has reached my personal aims, as players will hopefully come back again and again in order to get a higher score.

My final list of features:

• 3D graphics (with textures and animations)

• 2D graphics (with textures and animations)

• HUD (health bar)

• GUI (score)

• Menu

• Instructions

• Loading screen

• Game over screen

• Multiple levels

• Local multiplayer

• Multi-directional player movement

• Enemy AI

• Collision detection

• Game logic (Score points within points cube)

• Power-ups (In multiplayer level)

• Sound track

• Sound effects

• Resizeable window

• Timer

Programming language: C++
Programming Environment: Microsoft Visual Studio Express 2013
Platform: Windows
Toolkits: OpenGL, SDL2, SDL2_Mixer, GLEW, Physx, Freetype, GLM

The final submission video can be viewed here: https://www.youtube.com/watch?v=y8o8gf_O4dU
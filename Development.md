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

After editing a model loader class that was given to me by a peer, I have managed to load in an .obj file for the player character. I have attempted to attach the player model movement and rotation to the camera's however, this feature will require more work to implement correctly.
The program at its current stage can be viewed at: https://www.youtube.com/watch?v=F0nJgbsG7-o
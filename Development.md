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
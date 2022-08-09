### Demo Songs:
There are 3 demo songs in the `Songs` folder. These are demo, default and test.
### New Songs:
To add a new song you have to create a new folder in the `Songs` folder and name it the name of the song (without spaces).

Then just add the WAVE file (.wav) to it with the same name as the folder.

### Start Up:
Open BoomBoom.exe in the `BoomBoomEngine/build/Engine/Debug` directory. 
(May be Release instead of Debug if build was done with release)

In the console instructions will appear but you just have to write the song name (folder and WAVE file have to exist) and press enter.
The engine will open in edit mode to edit the selected song.

![Main](https://user-images.githubusercontent.com/49927282/176779076-6425ff33-fef6-44d9-a2df-1c4d03a8919a.PNG)

### Edit:
In edit mode you can create new notes and it works better when changing to play mode and back to continue the song.

With the arrow keys you can move the cursor and with the spacebar you can create a new note at the cursors location.

With the Enter key you can save the changes to the song which will be stored in the data.song file inside the song directory (`Songs/songname/`).

With the D key you can acces the camera controls and with the mouse you can move freely the view of the camera.

With the R key you can reset the song so it goes back to the start.
With the Q key you can change the selected song. You have to go back to the console and write the new song's name.
With the Escape key you turn off the engine.

With the F2 key you can enter Play mode.

### Play Mode
With F2 you enter play mode where you can play the created song. Here the song will advance and the song audio will be played.

With the Z, X, C, V and B keys you control the controller keys and with either the Up arrow or the Down arrow keys you play the pressed keys.

When a note passes through the controller you can press that key (Z, X, C, V or B) and the Up or Down arrow keys you will recieve a score based on how perfect was your timing and each time you press the up or down arrow keys you will see your total score in the console.

With the P key you can pause the game. And anytime in Play mode or Pause mode you can go back to Edit mode with the F1 key.

In Pause you can press R to reset the song.
### Change Background:
To change a songs background you can add a folder with the backgrounds name to the `Resources/Stage` directory and in that folder add 6 images (with the correct sizes so a skybox is highly recomended if not necesary) with the names posx, posy, posz, negx, negy, negz representing the 3 axes (X, Y, Z) and a positive and negative side.

After you did this back on the `Songs` directory you can access the `data.song` file and edit the first line to say the stage name (the folder created name). 2 Stages are included (Yokohama which is the default and San Francisco).

This module is written in Java. It recognizes Hand gesture and is able to post json to third party application.
Source code is in k-mirror/hand-recognition folder

# Hand recognition

The programm uses the well know opencv library to locate the hand. It mainly use the background removal technic to isolate the hand.
1. Calculate the background with builtin opencv feature.
1. Find the face with builtin opencv face detection
1. Calculate skin color average and build a skin mask
1. Apply skin mask to isolate all skin colored parts found in the picture
1. Remove the background
1. Remove the face

Then you only have some skinny color part including the Hand to follow. 
1. list all the objects
1. Remove small objects
1. Remove objects in the "low probability" area

Then you have your Hand !


This module is written in Java. It recognizes Hand gesture and is able to post json to third party application.
Source code is in k-mirror/hand-recognition folder. The opencv library 3.2  with the opencv jar is mandatory, the json-simple 1.1.1 libary is also mandatory.
## Credits
My code is inspired by various hand recognition code found on github:
* https://github.com/jujojujo2003/OpenCVHandGuesture
* https://github.com/zeruniverse/Gesture_Recognition

And various articles:
* http://www.pyimagesearch.com/2014/08/18/skin-detection-step-step-example-using-python-opencv/
* http://www.pyimagesearch.com/2015/09/14/ball-tracking-with-opencv/
* https://s-ln.in/2013/04/18/hand-tracking-and-gesture-detection-opencv/

## Hand recognition mecanism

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

## Starting the move recognition
Once hand is detected, the application calculate hand origin coordinates. It will uses this origin to decide wether or not the hand is moving around any direction.
This origin is updated once the hand stop moving.

## Following the hand

Once hand has been recognized and the absolute origin found, the application uses a buffer where hand position coordinates and hand height are stored.
This buffer is analysed and if a move is detected (ie the Hand is moving away from its absolute origin), all hand coordinates until the hand is back to the absolute origin area are copied to a new buffer, called the move Buffer. Each move is timestamp and marked as unprocessed.

The move Buffer is then analysed by a thread every MOVE_DETECTION_INTERVAL. It will decide if the Hand goes UP/DOWN/LEFT/RIGHT/UP-LEFT/UP-RIGHT/DOWN-LEFT/DOWN-RIGHT, move will be marked as processed and move event triggered.
Once processed and move age is higher than the MOVE_AGE_DELETE value (millisecond), the move is removed from the move buffer.

## Stopping hand move recognition
If the hand is not detected for HAND_REMOVE_TIMER millisecond, hand position buffer is flushed.

## The basic move detection states and flows
The following schematic sum up the flows application uses to follow the hand and detect moves.
It basically holds on two main timers:
* Hand Tracking Timer
  >Started once Hand is first detected and absolute origin set.

  >Run tasks every HAND_TRACKING_INTERVAL millisecond

  >Stopped when hand is not detected for HAND_REMOVE_TIMER millisecond

* Hand End Tracking Timer
  >Started when no Hand are detected and tracking in progress (ie Hand Tracking Timer started)

  >Run tasks once

  >Stopped if Hand detected during the HAND_REMOVE_TIMER intervall

![Flow](https://github.com/roiKosmic/k-mirror/blob/master/wiki/flow.png)


## The click move
The click move is detected when the user close the hand. When hand is detected, the height is stored in the hand position buffer. Between two position, the application checked if the hand height minimized and if the hand is static.
If both condition are met, the click event is triggered.
The height variation must be higher than HAND_CLICK_THRESHOLD pixels and the hand is considered static if the last frame hand x position is not above HAND_CLICK_X_MOVE_LIMITS pixel from the absolute origin.
 
## Events definition
### Json Structure
When an event is triggered, a json string is generated.
```javascript
        {
         "event": <eventName>,
         "time" : <currentTime in millisecond>,
         "data" : <varies on event type>
        }
```
If the event is not filtered and a API_URL is defined, the json string will be posted to the given URL.
If the event is filtered it will be ignored.

### Supported Event
* HAND_DETECTED
  > This event is triggered when the application has detected an Hand

  > data part of the json gives reason of detection

  > reason : Hand first detection | Hand back before tracker timer expired | 

* HAND_NOT_DETECTED
  > This event is triggered when hand was detected but it left.

  > data part of the json string gives more information

  > reason : Hand left and tracker timer expired | Hand left before tracker timer has started

* HAND_ORIGIN_SET
  > This event is triggered when hand has first be detected and the absolute origin calculated
 
  > data part of the json string gives the absolute origin coordinates
  
  > data : {"xorigin": xvalue,"yorigin": yvalue}
 
* HAND_ORIGIN_UPDATED
  > This event is triggered when an Hand absolute origin has been set but the hand is now fixed at another position. The absolute origin thus needs to be updated
 
  > data part of the json string gives the new absolute origin coordinates
  
  > data : {"xorigin": xvalue,"yorigin": yvalue}

* FALSE_POSITIVE
   > This event is triggered when the application decides not to select any objects as an Hand

   > data part of the json string gives the explanation of the decision

   > reason : Hand object too close to face

* MOVE
   > This event is triggered when a move has been found

   > data part of the json string gives information about the move direction

   > "data" : {"yMove": null | "UP" | "DOWN", "xMove": null | "LEFT" | "RIGHT", "angle" : radian_value }

* MOVE_CANCEL
  > This event is triggered when a move has been detected but application does not have enough information to take a decision about move direction. The move is then flush from the move buffer.

  > data part of the json string gives information about the decision

  > reason : "Too short to decide"

* HAND_CLICK
  > This event is triggered when the hand height changes, the application treats it as a Click event
 
  > "data":{"reason":"height change"}

## Tuning hand recognition and move detection



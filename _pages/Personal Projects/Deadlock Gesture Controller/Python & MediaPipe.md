---
title: "Python & MediaPipe"
date: "2026-12-09"
tags:
    - deadlock
    - python
    - mediapipe
thumbnail: "/assets/img/thumbnail/deadlock.jpg"
---

### Introduction
***
In order to create a gesture controller that is capable of recognizing hands the first thing I found while searching the web was the MediaPipe framework. The MediaPipe framework allows users to use local machine learning (ML) solutions to analyze data like video, images, or audio. One specific "task" known as [MediaPipe Gesture Recognizer](https://developers.google.com/edge/mediapipe/solutions/vision/gesture_recognizer?tab=Python#handle_and_display_results) recognizes several gestures in real time, and returns not only the recognized gesture as a result, but also landmarks of the detected hands.


### Coding
***
You can find the github repository for this project [here](https://github.com/seventyz/Deadlock_Gesture_Controller).

The model that the Gesture Recognizer uses is provided by Google, but you have the ability to create your own as well. I decided for simplicity to use the provided one as it already has a variety of gestures and can detect 21 hand-knuckle coordinates.

<img src="/assets/img/gesture.png" width="200">
<img src="/assets/img/hand.png" width="200">

MediaPipe also relies on the cv2 library to receive video input, and there isn't clear Google documentation on how to implement this well. So, I found this [article](https://medium.com/@florian-trautweiler/real-time-hand-tracking-in-python-e2bcdd0feace) that went into detail on how to set up the cv2 library to give data to the Media Pipe model. Although it is based on an older version of MediaPipe, it still works for the current version as well.

In additon to this, I used the keyboard and pyautogui libraries to implement keyboard and mouse interaction, which was inspired by another [github project](https://github.com/whitehatboy005/Virtual-Mouse).

### Testing
***
After setting up a basic keyboard interaction scheme, I launched Deadlock to test the script. However, it appeared that it didn't seem to be functioning well as the mouse interaction didn't work at all, and very occasionally the ability interaction input would fire. Weirdly enough, the mouse interaction does work when running the script on the desktop. I believe that the amount of resources it takes to run the model and Deadlock at the same time may be causing the issue.

My next steps at this time are to find another method of recognizing hand gestures that doesn't require the use of a LLM due to the amount of resources it uses, and when I do I will write another post.

**Thanks for reading!**
{: style="text-align: center;"}
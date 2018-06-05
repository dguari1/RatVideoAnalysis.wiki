Before starting the processing of individual videos, the user is recommended to record a few frames of the image background (image without the animal face). The image background is required for successful tracking. Next you can see an example of a typical frame during a behavior experiment and a typical frame of the background. 

### Typical Frame
<img src="https://github.com/dguari1/RatVideoAnalysis/blob/master/wiki/images/frame_example.png" width="400">

### Background
<img src="https://github.com/dguari1/RatVideoAnalysis/blob/master/wiki/images/background.png" width="400">

# File selection 

The first step is to load the video frames into the program, for this click in 

**File>Select Folder (Ctrl+F)**

This will allow you to search for the folder containing the video frames in a new window, click **Select Folder** and you should see the first frame loaded into the program. 

## Video Playback 

Once the folder with the frames is selected, is possible to reproduce the video frame by frame inside the program. There are three different playback options
1. Frame by Frame:
   - to move forward click on  **Video>Move Forward (Shift+D)**  
   - to move backward click on  **Video>Move Backward (Shift+A)**    
2. As video:  
   - You can play the frames as a video by clicking on **Video>Play Movie (Shift+Z)**  
   - Once the video is playing, playback can be stopped by clicking **Video>Stop Movie (Shift+S)**  
   - Playback speed can be modified by clicking **Video>PlayBack Speed (Shift+P)**   
3. Progress Bar:
  - You can use the progress bar at the bottom of the frame to easily visualize all the frames in the video 
  <img src="https://github.com/dguari1/RatVideoAnalysis/blob/master/wiki/images/progress_bar.png" width="400"><br/>   
4. Goto Frame:
   - You can easily go to any individual frame in the recording by clicking **Video>GoTo Frame (Shift+F)** 

# Background Removal

Once the frames are loaded, is necessary to inform the algorithm were the frame (s) containing the background is located, this can be done by clicking<br/> **Image>Background>Load BackGround (Ctrl+B)**   
The algorithm will take all the images in the folder and find an _average_ background which will be removed from each video frame. Here is an example of an frame after background removal. 
<img src="https://github.com/dguari1/RatVideoAnalysis/blob/master/wiki/images/background_removed.png" width="400"><br/>  

Alternatively, background can be removed by threshold clicking<br/> **Image>Background>Find Threshold (Ctrl+T)**<br/>
However, this method of background removal is not recommended unless the background illumination is perfectly constant (which is very difficult to achieve). 

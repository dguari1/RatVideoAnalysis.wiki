## Videos
As mentioned, this software requires a folder with the individual video frames rather than a video. You can use the program to extract the frames of a video file. This can be achieved by clicking <br/>
**File>Select Video (Ctrl+V)**<br/>
This will allow you to select a video file, a new window with a proposed folder and an estimate folder size will be opened. You can modify the desired folder location. However, it is recommended to use a new folder to store the frames. The frames will be stored as .tiff files.<br/>
This process is slow and can take several minutes for a few seconds of high-speed videos. Besides, you will use twice the memory if you keep the folder with the frames and the video file. It is recommended to set-up your camera so that it outputs individual frames instead of videos. 

## Manual Marking 

This software allows you to create databases of manually tracked videos, this is a lengthy process but is useful for validation of automatic results and to process difficult videos (poor whiskers visibility and/or illumination).<br/>
Manual marking can be started after selecting a folder with the frames **(Ctrl+F)** and selecting the face center **(Ctrl+C)**. The manual marking process can be initialized by clicking <br/>
**Analysis>Manual estimation (Ctrl+I)** <br/>

After entering the manual estimation mode, you can left-click on the most rostral or most caudal whisker on one side of the face. This will create a circular ROI (yellow circle) with a radius equal to the distance between the origin and the selected point <br/>
<img src="https://github.com/dguari1/RatVideoAnalysis/blob/master/wiki/images/manual1.png" width="600"><br/>

Next, you must click on the most rostral and caudal whiskers in both sides of the face, note that you can only click around the circular ROI, the software won't allow you to select a point elsewhere. When you click on an appropriate point (in the ROI), a line connecting the selected point to the origin will appear validating the point selection. Once you select the most rostral and most caudal whiskers in one side, a mid-angle line will appear. You can then move on to the next side of the face. <br/>
<img src="https://github.com/dguari1/RatVideoAnalysis/blob/master/wiki/images/manual2.png" width="600"><br/><br/>

If you make a mistake selecting a point, a simple double-click (left-click) will erase all points in the current frame and will allow you to selected the whiskers again. The ROI will not be modified, it will be the same selected at the initial frame. If you want to modify the circular ROI you need to start again. <br/>

One a frame is finished (blue line present in both sides of the face) you can move to the next frame pressing **(Shift + D)** to continue marking, or go back to the previous frame pressing **(Shift+A)** for corrections. <br/>

Once you are done, a right-click will quit the manual estimation model. Results will be stored in memory and can be visualized and saved to CSV file. Data not saved will be loss after closing the program.

## Rotation

If the image is rotated and the rostrocaudal midline cannot be defined as a horizontal line, is possible to rotate the frame by any angle by clicking <br/>
**Image>Rotation>Rotate Image (Ctrl+N)**<br/>
The rotation will be applied to all the frames but won't affect the frames stores in memory. <br/><br/>
Rotation can be reset by clicking <br/>
**Image>Rotation>Reset Rotation (Ctrl+U)**

## Screenshot

You can take a screenshot of the current view by clicking <br/>
**Image>Take Screenshot (Ctrl+K)**

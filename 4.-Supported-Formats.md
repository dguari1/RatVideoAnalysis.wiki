Whisker Analysis works with sequences of images files, the program cannot process video files (see below). Accepted image formats are as follows: 
* '.png' 
* '.jpg' 
* '.jpeg' 
* '.bmp'
* '.tif' 
* '.tiff'

Other image formats are not accepted and should be converted before using the software. 

Images names should be in sequential order, here is an example of three sequential frames
1. Basler acA800-510uc (22501173)_20180309_152847219_0030.tiff
2. Basler acA800-510uc (22501173)_20180309_152847219_0031.tiff
3. Basler acA800-510uc (22501173)_20180309_152847219_0032.tiff

The algorithm will read the files in the folder and organize them according to their name.

# Videos
Though the software does not process videos, it includes a functionality to transform video sequences (.avi and .mp4 only) info a sequence of .tiff files. This is a slow process and is not recommended. Preferable you should set up the camera to output a sequence of images instead of a video. 

To transform the video into a sequence of click on **File > Select Video** 

This will open a dialog window asking for a folder to store the images and will provide an approximate folder size. Click **Accept** to start the _slow_ process. Once the process is finished, the program will load the images for processing.  

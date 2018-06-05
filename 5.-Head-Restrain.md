animals head should be at a fixed position throughout the recording, for this is possible to use a head-restrain that does not occlude the camera's view. 

In our set up, we used the head-restrain described here:

Hadlock, T., Kowaleski, J., Mackinnon, S., & Heaton, J. T. (2007). A novel method of head fixation for the study of rodent facial function. Experimental neurology, 205(1), 279-282. 

but users are free to use any head-restrain available in their set-up.

## Non-restrain rodents

The algorithm can be modified to work with non-restrain rodents. For this, the detection of Eyes and tip of the snout performed in the first video frame must be performed for every frame in the video. These three points (center of mass or each eye and tip of the snout) provide a head-center reference frame that can be used to tracking. See

Knutsen, P. M., Derdikman, D., & Ahissar, E. (2005). Tracking whisker and head movements in unrestrained behaving rodents. Journal of neurophysiology, 93(4), 2294-2301.

for tips on how to implement this.
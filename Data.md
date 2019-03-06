The data are all available on GCP: gs://uga-dsp/project2

In that parent folder, you’ll find two subfolders: data and masks.

• Data contains a bunch of folders (325 of them), named as hashes, each of which contains 100 consecutive frames of a grayscale video of cilia.

![](https://github.com/dsp-uga/team-hasay/blob/master/images/cilia.PNG)

**LEFT:** A single frame from the grayscale video.
**RIGHT:** A 3-label segmentation of the video (0: background, 1: cell, 2: cilia).\
The “cilia” label is what we are trying to segment.

Masks contains a number of PNG images (211 of them), named as hashes (corresponding to the subfolders of data), that identify regions of the corresponding videos where cilia is.

Below you can see moving cilia in the GIF where you can see that it feels like moving hair.

![](https://github.com/dsp-uga/team-hasay/blob/master/images/cilia.gif)

Also within the parent folder are two text files: train.txt and test.txt. They contain the names, one per line, of the videos in each dataset. Correspondingly, you will only find masks in the masks folder for those named in train.txt; the others, you’ll need to predict (and are on AutoLab)! The training / testing split is 65 / 35, which equates to about 211 videos for training and 114 for testing.

The data itself are grayscale 8-bit images taken with [DIC optics](https://en.wikipedia.org/wiki/Differential_interference_contrast_microscopy) of cilia biopsies [published in this 2015 study.](http://stm.sciencemag.org/content/7/299/299ra124) For each video, you are provided 100 subsequent frames, which is roughly equal to about 0.5 seconds of real-time video (the framerate of each video is 200 fps). Since the videos are grayscale, if you read a single frame in and notice its data structure contains three color channels, you can safely pick one and drop the other two. Same goes for the masks. Speaking of the masks: each mask is the same spatial dimensions (height, width) as the corresponding video. Each pixel, however, is colored according to what it contains in the video:

•	2 corresponds to cilia (what you want to predict!)\
•	1 corresponds to a cell\
•	0 corresponds to background (neither a cell nor cilia)

**References**

Project 2 write up for the data details

https://ciliopathyalliance.org/cilia (cilia GIF is taken from this website)
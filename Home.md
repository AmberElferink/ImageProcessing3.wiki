# Introduction
This assignment was made for the Image Processing course. For this assignment, we wanted to create a practical algorithm that could be applied and be useful in a real-life situation. Inspiration came from FAIR2Media, an acquainted design studio which is working on a table with a beamer projecting images on top of it. In the current iteration, the projection is always the same map. Through interaction with the table, the projection would update, allowing for interaction with the software. Since hands are a natural way to interact, our goal is to develop an algorithm that could detect the position of hands above a projected table and could distinguish between pointing hands and spread hands. 
The assignment specified that it was not allowed to use external image processing libraries. This means all code to manipulate the image has been written by ourselves.

# Requirements
Because the beamer is fixed at a certain height above the table, there is not a lot of variation in size of hands, aside from the real-life size. However, this difference in scale is near negligible. For our collection of photos, there was no variation in light conditions. Many different photos of hands were taken, with variations in rotation in relation to the table, partial occlusions caused by the projection, arms with or without sleeves and hands either pointing or spread out. We also assume only one hand at a time can be detected. This resulted in the following context table: 

Criterium 	        Possible values 
Minimum/maximum size 	Any size, but automatically cropped to 438x264 
Lightning variations 	Constant, caused by beamer 
Rotation variations 	Multiple different rotations 
Occlusion 	        Often partially occluded by projection 
Other 	                Arms with/without sleeves, hands pointing/spread 

The main processing pipeline works as follows:
* Preprocessing.
* Extracting the hand or other largest detected object from the image.
* Object recognition
* Refinement

# Preprocessing
The preprocessing pipeline to threshold and extract the hand from the image was custom built. Normal automatic threshold methods could not be used, due to the peak to be extracted from the histogram was very low. Most normal automatic thresholding algorithms are built to extract relatively large peaks.

![Histogram with region of the hand](https://i.imgur.com/pIru1Ix.png)

_The hand exists within the region from about 70 to 90. This peak is too small to extract by normal automatic thresholding methods._
Our algorithm consists of: 
0. Crop the image to the edge of the table, convert to greyscale and auto contrast.
1. Threshold the greyscale image, starting at a threshold value of 70.
2. Apply an opening filter to get rid of any noisy pixels (3x3 filter).
3. Apply a region labeling algorithm, count the number of regions and return the bounding box of the largest region.
4. If the number of regions increased compared to the previous iteration, don’t update the bounding box.
5. Repeat steps 1-4 on the image derived from step 0 with an incrementing threshold value until the difference between the smallest number of regions and the current number of regions is larger than 3.
6. Return the thresholded opened cut-out of the bounding box of the largest labeled region.

![Thresholded hand image at 80, 88 and 92.](https://i.imgur.com/OFzmded.png)
_Example of an image thresholded at 80, 88 and 92 respectively. 88 was found to be the optimal threshold, while 92 was the point where the algorithm stopped running because more than 3 new regions were introduced._



# Lab Assignment 3:
# Question:
Write a spark program for the following Machine Learning Tasks.  
A group of primatologists wants to study the details of the daily movement, activities, and interactions of a group of 6 chimpanzees living on "chimp island" - a natural, though somewhat open habitat about 50 meters in diameter, bounded on all sides by water, in the San-Diego zoo. Since they don't want to sit all day every day recording the second-by second positions and activities of the chimps, they have come to you, a computer vision expert, for automated assistance. They are interested in both compiling statistics about the movement and location of individuals, and in the frequency and locations of different interactions and activities (feeding, sleeping, grooming, fighting, etc.) They are willing to help in labeling relevant activities, even to the point of answering a few hundred quick questions per day of data (what's she doing here?), but they don't want to sit through 24 hours of video to do it. Ultimately they want an automated database that they can use to find out how many hours a day chimp Jane sleeps and where, histogram preferred eating locations, obtain statistics on who grooms whom, etc. 
# Question 1.1:
Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities and interaction. Define your own datasets.
# Datasets:
First the location of the Zoo is split into grids so that we identify each block by unique numbers.The first column of the dataset represents the location index of the zoo and the corresponding columns represents the readings of different activities of a chimpanzee.

Example: At 1.0 location index, the reading of chimpanzee x for various activities such as sleeping-3.45, fighting-4.32, grooming-5.64, feeding-2.19,etc.
# Result:
training Mean Squared Error:25.21195887456516

test Mean Squared Error:31.808606006181023
# Screen shot:
# Input:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-3/documentation/linear_input.png)
# Output:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-3/documentation/linear.png)
# Question 1.2:
Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets.
# Datasets:
Here, the first column represents the location index of the zoo and the second column represents a particular activity reading of all chimpanzees.

Example: At 1.0 location index, the reading of activity sleeping of all chimpanzees is 1.67
# Result
Within Set Sum of Squared Errors: 0.028700000000001412
# Screen shot:
# Input:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-3/documentation/k-means_input.png)
# Output:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-3/documentation/K-means.png)
# Question:
Build a simple application to give the summary of a video by using Clarifai API. Using OpenImg Library to the key-frame images from the clarifai API.
# Output:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-3/documentation/summary.png)

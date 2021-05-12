In this practice we are going to compute the directional derivatives of an image. This technique is commonly used for edge detection.

In order to do this, matLab provides us a function called "imgradientxy()". We use it because we want to compute our drivatives in both "x" and "y" axis. We have to mention that we found another function called "imgradientxyz()", but we didn´t want three-direction derivatives.

The use of the function "imgradientxy()", help us with the implementation of the code, becasue it computes directly the directional derivative of our image just indicating the mathematical method that we want. We have 4 different methods that can be used to computed the corresponding derivatives: sobel, prewitt, central and intermediate. Each method use its particular way of computing the derivative. So we just have to indicate which one we want. 

Our application displays a simple menu with four different options, each one corresponds with a method mentioned before. Once we have selected what we want, a figure with our transformed image and a tittle is shown.

Code implementation:

Firstly, we have to map our rgb image to a gray-scale image by the matlab function "rgb2gray(). After this, we can use our main function "imgradientxyz()"without problems. For each option, we have to set out gray-image and the method as the parameters. The function returns two vectors that corresponds with the corresponding x-axis derivative and y-axis derivative. 
The final image is shown by using the function "imshowpair()" that recieves the two vectors as parameters.
Finally, we add a tittle indicating the mathematical method that has been used.

You can see the video on youTube: https://youtu.be/xpFgjMmzxx8


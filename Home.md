Welcome to the CEUImgProc wiki!

Histogram equalization:

The objetive of this practice is to achieve the histogram equalization of our original image. In other words, what we want is to remap our image so that its histogram is as close to a constant as possible. By doing this, we maximize the contrast evenly across the entire intensity range.

We have designed a simple application that allow us to chose between two different ways of computing the histogram equalization. We could select either the luminance or the color bands button.

What is the difference between them?

When we chose the luminance button the following steps take place:

Firstly, the luminance is computed by the formula and its corresponding weights: L=0.299*R+0.587*G+0.114*B. Then this luminance is send to the equalization function (designed by us). 

This function is going to receive the luminance and will compute in first place the CDF (cumulative distribution function). For this, we will need the corresponding bin counts that are obtained with the matlab function "histcounts", we had to set an specific range to obtain them properly. Then the CDF is obtained applying the formula CDF=(cdf-min(cdf))/(1-min(cdf))*255. In order reach our wanted CDF, we have to conver its values into unsigned 8-bit integers by the matlab function "uint8()".
The equalization is computed by using our transformed CDF as the corresponding look up table. For this, we have to set our original luminance and the CDF as the parameters that the matlab function "intlut()" recieves.
The equalized luminance is returned as the result of our equalization function.

Secondly, each channel of our original image is modified individually by multiplying it by the result of the division between the equalized luminance and the original luminance (Ap(:,:,1)=R.*(Lp./L) in this case we have the modification of the firts channel). We do the same for the three of them. By doing this, what we obtain is our equalized image however before showing it, we do a last transformation and use the function "uint8(our_image)" and set our equalized image as the parameter. With this we obtain a more realistic result.

When we select the color bands button the following steps take place:

Instead of computing the luminance, each channel is equalized individually (we will call our equalization function three times). Our original image is directly modified as we can see: Ap(:,:,1)=eq(app,R).
Finally, we do a last transformation and use the function "uint8(our_image)" and set our equalized image as the parameter. With this we obtain a more realistic result.

Talking about the results:

As we can see, the equalization for both methods is done properly. We can observe how the contrast of our image is increased. Nevertheless, depending on which option we have chosen we obtain slightly different results.

You can see the video on YouTube: https://youtu.be/YSbO0aAsQyA




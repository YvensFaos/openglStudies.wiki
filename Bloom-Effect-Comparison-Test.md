# Bloom Effect Comparison Test

![](https://github.com/YvensFaos/openglStudies/blob/master/wiki/images/BP%204%204.png?raw=true)

## Brief Description:
Bloom Effect is a post-processing effect that creates “areas” of light around bright areas of the image. Among others, the bloom effect processing time is determined by two factors:
* Downsampling of the original image: We can use a smaller version of the image to perform the post-processing operation.
* Blur Passes: How many times the blur effect will be performed to create the “area” of light effect.

The Gaussian Blur used is determined by a sampling area in the image. Its size is determined by code and highly affects the blur effect and its processing time.

Finally, the scene setup, such as the number of lights and the number of models as a significant cost to the total rendering time.

***

This prototype was built based on [one tutorial](https://learnopengl.com/Advanced-Lighting/Bloom) from the Learn OpenGL website, [one video](https://www.youtube.com/watch?v=LyoSSoYyfVU) from ThinMatrix Channel and built on my in-house Rendering Engine, [AnEngine](https://github.com/YvensFaos/openglStudies/tree/master/renderingEngine). The source code is available [here](https://github.com/YvensFaos/openglStudies/tree/master/bloomEffect).

***

Evaluation Proposal: Implement bloom in OpenGL and compare the FPS using different parameters for its properties and scene setup.

## Comparing Downsampling and Blur Passes

For this test, it was tested the downsampling of the scene from its original resolution (800,600), one half of it (1/2), one-quarter of it (1/4), one-eighth of it (1/8) and one-sixteenth of it (1/16). For the blur passes it was tested the values of 1, 2, 4 and 8 blur passes.

![The chart shows the results for the average FPS in 20 combinations of Downsample and Blur Passes.](https://github.com/YvensFaos/openglStudies/blob/master/wiki/images/bloom%20chart.png?raw=true)

The chart shows the results for the average FPS in 20 combinations of Downsample and Blur Passes.

### Analysis

The chart shows that from 2 Blur Passes onward, the regular resolution already achieves a total rendering time bellow 60 FPS (real-time). Thus, more than 2 Blur Passes would be detrimental to the overall experience of the application.

On the other extreme, rendering using a Downsample of 1/16 barely as any impact as the number of Blur Passes increases, especially after 4. The difference in FPS on from 4 to 8 passes, in this case, is only 5 FPS, and it could be mostly a subtle variation since the FPS is quite high at that point.

![](https://github.com/YvensFaos/openglStudies/blob/master/wiki/images/blurPassesCompare.png?raw=true)

The image above shows the difference between some of the tests. More specifically, it shows a portion of the final render with values of Downsampling from 1, 1/4 and 1/16 and with Blur Passes from 1, 4 and 8.

![](https://github.com/YvensFaos/openglStudies/blob/master/wiki/images/blurPassesCompare%20difference.png?raw=true)

The image above shows the visual difference of selected tests with the combination of Downsampling 1/4 and 4 Blur Passes. 

As a recommendation, the combination of Downsampling 1/4 and 4 Blur Passes seems to give the best visual results while achieving an average of 220 FPS. This case will be henceforth **named D1/4BP4**.



## Comparing Gaussian Area with D1/4BP4.


# Bloom Effect Comparison Test

![](https://github.com/YvensFaos/openglStudies/blob/master/wiki/images/BP%204%204.png?raw=true)

## Brief Description:
Bloom Effect is a post-processing effect that creates “areas” of light around bright areas of the image. Among others, the bloom effect processing time is determined by two factors:
* Downsampling of the original image: We can use a smaller version of the image to perform the post-processing operation.
* Blur Passes: How many times the blur effect will be performed to create the “area” of light effect.

The Gaussian Blur used is determined by a sampling area in the image. Its size is determined by code and highly affects the blur effect and its processing time.

Finally, the scene setup, such as the number of lights and the number of models as a significant cost to the total rendering time.

This prototype was built based on [one tutorial](https://learnopengl.com/Advanced-Lighting/Bloom) from the Learn OpenGL website, [Chapter 5](https://www.amazon.de/dp/1782167021/ref=sr_1_4?keywords=opengl+4+shading+cookbook&qid=1583397317&sr=8-4) from Wolff, D., OpenGL 4 shading language cookbook 2nd Edition (2013), [one video](https://www.youtube.com/watch?v=LyoSSoYyfVU) from ThinMatrix Channel and built on my in-house Rendering Engine, [AnEngine](https://github.com/YvensFaos/openglStudies/tree/master/renderingEngine). The source code is available [here](https://github.com/YvensFaos/openglStudies/tree/master/bloomEffect).

**Evaluation Proposal:** Implement bloom in OpenGL and compare the FPS using different parameters for its properties and scene setup.

**Relevance:** Bloom effect is widely used in modern games and simulations to improve their level of realism (Mikhaylyuk, M. V., Timokhin, P. Y., & Torgashev, M. A. (2015).). It has been used since the early 2000s, in games such as Splinter Cell and Project Gotham (Real-Time Glow. (2004, May 26)), up to the new render pipeline in Unity 3D (Unity 3D Manual - Bloom).

* Mikhaylyuk, M. V., Timokhin, P. Y., & Torgashev, M. A. (2015). The method of real-time implementation of tone mapping and bloom effect. Programming and Computer Software, 41(5), 289-294.
* Gamasutra. Real-Time Glow. (2004, May 26). Retrieved March 8, 2020, from https://www.gamasutra.com/view/feature/2107/realtime_glow.php
* Unity 3D Manual - Bloom. (2019, February 24). Retrieved from https://docs.unity3d.com/Manual/PostProcessing-Bloom.html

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

The Gaussian Blur used by the Bloom Effect is a 2D function that uses weights to calculate the contribution of the nearby pixels to the pixel being blurred. Its formula requires a parameter σ that controls the width of the Gaussian Curve. It also requires a certain area to be covered per pixel to be determined. This area will be henceforth called the Sampling Area. 

In other terms, the sampling area defines how many pixels surrounding a certain pixel will be used to calculate the blur, while the σ is used by the formula to calculate the influence of each surrounding pixel.

For the tests in the first section, σ = 2.0 and the Sampling area S was 10. The image below shows the FPS comparison using different values for S.

![](https://github.com/YvensFaos/openglStudies/blob/master/wiki/images/bloom%20chart%20gaussian%20sampling.png?raw=true)

### Analysis

The small difference between results from S = 1 until S = 16 shows that there is little to no impact in the FPS while changing the Sampling Area. It is probably due to the number of pixels being used in the calculation to still be fairly low. For instance, S = 16 uses 256 pixels per pixel calculation. However, as S increases beyond that point, for example for S = 32 (1024 pixels). As a matter of example, using S = 128 resulted in an average of 150 FPS. That would be equivalent to using D1/2BP2.

In terms of visual difference, since σ = 2.0, after S = 10, the additional contribution of nearby pixels added by increasing S does not affect the final result. In order to allow their contribution, a higher value of σ should be used.

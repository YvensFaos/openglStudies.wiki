# Bloom Effect Comparison Test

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

For this test, it was tested the downsampling of the scene from its original resolution (800,600), one half of it, one-quarter of it, one-eighth of it and one-sixteenth of it. For the blur passes it was tested the values of 1, 2, 4 and 8 blur passes.



Welcome to the 2DNormalSynthesis wiki!

# Relevance
Unity has recently been pushing the state of the art for 2D lighting with their new 2D lighting system.
To get better results out of the new lighting system you will need to use normal maps.
In order to reduce workload for artists and since I wanted to use 2D Sprite normal maps for my [2D ray tracer](https://github.com/Legion-Engine/Unity2DRaycast), I created this unity tool to generate normal maps.

# Background
In order to generate normal maps I grayscale the input texture and based on the difference on the x & y axis create a normal vector.
To improve the results I imported [ImageMagick](https://imagemagick.org/index.php) to enable easy to implement image effects.
Current implemented effects are:
* gaussian blur 
* Emboss 
* Adaptive thresholding & auto thresholding

If you want to implement your own custom effects you just need to create a class that inherits from the abstract class "AbstractEffect", through reflection your image effect should show up in the image processer and all public variables should be editable.

# Setup
If you want to use this tool make sure that the texture you want to use has "Read/Write Enabled" checked under advanced settings.
The Editor window "Normal Generator" should be found under the new dropdwon Texture processor. 
Exporting the normal map will exort it to your asset root folder, make sure to refresh the unity project view to find the newly exported file.
Welcome to the TFCAutoForging wiki!
# How to Customize the Image Display for Forging Guidance?

First, please research how to create resource packs on your own.

The modifiable resource file is located at `assets/tfcaf/textures/gui/...` and is named "highlight_step.png".

The texture file contains m*n frames of images arranged in n rows and m columns. Each image has a width of x px and a height of y px, where x and y can be unequal.

These m*n frames are tightly arranged, so the entire canvas has a width of m*x px and a height of n*y px.

For an example, you can unpack the mod and check. The default texture has 4*4=16 frames, each frame is 18*18 px, and the canvas size is 72*72 px. You'll notice that the default texture has large and small frames; the large frame is 18px on each side, while the small frame is 16px with a 1px margin around it.

After creating your own texture, you need to modify the configuration file. The values that need to be changed are:

- `totalFrames`: Total number of animation frames, default is 16
- `highlightStepCooldown`: Duration of each frame's rendering in ticks, default is 2
- `framesPerRow`: Number of frames per row in the texture file, default is 4
- `framesPerColumn`: Number of frames per column, default is 4
- `textureWidth`: Width of each frame, default is 18
- `textureHeight`: Height of each frame, default is 18

Since the size of each frame and the number of animation frames can be customized, you can create cool effects beyond just colorful squares.

The upper and lower limits for each value are explained in the configuration file. Please plan accordingly before creating your texture.

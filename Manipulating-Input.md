To understand how image editing can bias our outcomes, let's take a brief look at how style transfer exploits the properties of a neural network to make images

# Neural networks understand images as layers
<img src="https://github.com/skinjester/visual-strategies/blob/master/neural-layers.png" vspace="16"/>

- **Lower layers** of the network understand simple details like edges, gradients and textures
- **Higher layers** of the network understand increasingly complex features that we recognize as parts of objects

Neural-style synthesizes new images by correlating the lower level representation of the Style image (edges, textures) with the higher level representation of the Content image.

<img src="https://github.com/skinjester/visual-strategies/blob/master/style-transfer-example.png" vspace="16"/>

This Haeckel image works well as a style because it has a lot of directional high frequency detail. The lines all and colors all move in different directions. The Visible Human image works well as a style because it has a full range of tonal values, with varying levels of intricate detail. These surfaces "attract" the style details and provide them a well defined place in which to self-organize.

Other images provide different opportunities.

# Edit one of the Style Images
1. You'll need to open these images from your Desktop user folder in an image editor.
    - Simple tools such as Preview.app or MSPaint are suitable for our purposes. 
2. Make a simple edit to the Style image, such as drawing a colored rectangle on the image
3. Save the image
    - Give the image a unique name so you don't overwrite the original file
    - Avoid using any spaces in the new filename
4. Copy the new image to the **pictures** folder inside your user folder on the server (using FileZilla)

# Edit the rendering script to use the new image
1. You should already have the **render-512.sh** script open in a text editor
    - if not, review the steps in [Choosing Content and Style](https://github.com/skinjester/visual-strategies/wiki/Choosing-content-and-style) 

2. Look for the lines in the script stating:
```shell
# Replace this with the filename of your style image
STYLE_IMAGE=style-basket.jpg
```

3. Replace the STYLE_IMAGE file name with your new file name. For example, if the file name of your newly created image is **awesomestyle.jpg,** you would type:
```shell
# Replace this with the filename of your content image
CONTENT_IMAGE=awesomestyle.jpg
```

4. **Save** the rendering script. This will overwrite the previous version.

# Upload the edited script to the server with FileZilla
The change you made to the script is still in your Desktop user folder. You need to upload this script to the server so that when you run the script it will use the new Style image.
1. Confirm that FileZilla's right-panel is showing your user folder 
2. **Drag** the **render-512.sh** script from your Desktop user folder into any empty part of FileZilla's lower-right panel
3. FileZilla will alert you that the **Target file already exists**
4. Click **OK** to overwrite the file

# Render
1. **Click** anywhere inside the Terminal window to make it active
2. Press the Up-Arrow key on your keyboard to automatically enter the previous command. The Terminal window displays:
```shell
./render-512.sh
```
3. Press **Enter**

The rendering process starts again. When it completes, go back to FileZilla 

# Review
1. In the right-panel click on your user folder
2. Press the **F5** key to refresh the file listing
    - The recent rendering job created a new output folder, named  **##-temp**
    - everytime you start a rendering job, a new **##-temp** folder is created, where **##** will be some value like **01, 02, 03, etc..**.
3. **Select** the **##-temp** folder
4. **Right-click > Download** the **##-temp** folder to your Desktop



# Manipulating Input completed
You are now ready to explore [High-resolution output](https://github.com/skinjester/visual-strategies/wiki/High-Resolution-output)
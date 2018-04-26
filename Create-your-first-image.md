# Hello World
We will run the `render-512.sh` rendering script using the default **Content** and **Style** images. In other words, we will create a new image where `content-1.jpg` is redrawn in the style of `style-basket.jpg`

content-1.jpg | style-basket.jpg
:-------------------------:|:-------------------------:
<img src="https://github.com/skinjester/visual-strategies/blob/master/content-1.jpg" width='320' vspace="16"/>  |  <img src="https://github.com/skinjester/visual-strategies/blob/master/style-basket.jpg" width='320' vspace="16"/>

# Go to the Terminal
<img src="https://github.com/skinjester/visual-strategies/blob/master/cli-ui-1.png" vspace="16"/> 

1. **Click** anywhere inside the Terminal window to make it active
2. **Type** this command then press **Enter**
```shell
./render-512.sh
```
# The rendering process begins
<img src="https://github.com/skinjester/visual-strategies/blob/master/rendering-iterations.png" vspace="16"/> 

After a moment, the readout fills with details from the neural-style program while it runs. The rendering process should finish in about a minute. Style transfer imagery isn't painted all at once. The _neural-style_ algorithm actually runs repeatedly to synthesize a new picture. The readout in the console shows, among other things, how many times _neural-style_ has iterated. When the number of iterations reaches **1000,** it's finished.

# Viewing the output
We will use FileZilla to transfer the output from the server to the Desktop where we can more easily view it.

1. In the right-panel click on your user folder
2. Press the **F5** key to refresh the file listing (every time changes have been made to the server, we must refresh the view so that FileZilla knows to update the listing) 
3. **Select** the **temp** folder inside your user folder
4. **Right-click > Download** the **temp** folder to your Desktop
    - you can also drag the **temp** folder into the lower-left panel

The temp folder will appear on your Desktop shortly. Open it and view the files within. You will notice that several images have been rendered.
- **render-512.png:** this is the fully rendered image after 1000 iterations of _neural-style_
- **render-512_###.png:** these are the intermediate results, saved every 100 iterations

# Repeat the process
Before moving on to the next activity, let's repeat the rendering process.
1. Rename the **temp** folder saved to your Desktop as something else.
    - This isn't strictly necessary, but every time we render an image we'll download the output folder from the server to the Desktop. The output folders are automatically given generic names (**temp, 01-temp, 02-temp,** ...) Unique names may help you identify these folders more clearly.
2. Go to the Terminal window and click anywhere inside of it to make it active
3. Press the Up-Arrow key on your keyboard to automatically enter the previous command. The Terminal window displays:
```shell
./render-512.sh
```
4. Press **Enter**

The rendering process starts again. When it completes, go to FileZilla 
1. In the right-panel click on your user folder
2. Press the **F5** key to refresh the file listing
    - The recent rendering job created a new output folder, named **01-temp**
3. **Select** the **01-temp** folder
4. **Right-click > Download** the **temp** folder to your Desktop

Open this folder and view the images inside. If you were to compare them with your previous output you'd find they were identical. It's important to note that neural artistic style transfer is a deterministic process. Given the same inputs, it will always produce the same output.

# Create your first image completed
You are now ready to [Choose content and style](https://github.com/skinjester/visual-strategies/wiki/Choosing-content-and-style)


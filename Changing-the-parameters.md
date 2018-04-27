This describes how to change the parameters
describe the parameters exposed in the script
- style vs content weight
    - the ratio between these two values makes a difference
    - the magnitude of these two values makes a difference

provide examples from jcjohnsom repo of style weight vs content weight

## Content / Style Tradeoff
_(these comparisons are included from [Justin Johnson's](https://github.com/jcjohnson) [neural-style repository](https://github.com/jcjohnson/neural-style))_

The algorithm allows the user to trade-off the relative weight of the style and content reconstruction terms,
as shown in this example where we port the style of Picasso's 1907 self-portrait onto Brad Pitt:

<div align="center">
<img src="https://raw.githubusercontent.com/jcjohnson/neural-style/master/examples/inputs/picasso_selfport1907.jpg" height="220px">
<img src="https://raw.githubusercontent.com/jcjohnson/neural-style/master/examples/inputs/brad_pitt.jpg" height="220px">
</div>

<div align="center">
<img src="https://raw.githubusercontent.com/jcjohnson/neural-style/master/examples/outputs/pitt_picasso_content_5_style_10.png" height="220px">
<img src="https://raw.githubusercontent.com/jcjohnson/neural-style/master/examples/outputs/pitt_picasso_content_1_style_10.png" height="220px">
<img src="https://raw.githubusercontent.com/jcjohnson/neural-style/master/examples/outputs/pitt_picasso_content_01_style_10.png" height="220px">
<img src="https://raw.githubusercontent.com/jcjohnson/neural-style/master/examples/outputs/pitt_picasso_content_0025_style_10.png" height="220px">
</div>

### Style Scale

By resizing the style image before extracting style features, we can control the types of artistic
features that are transfered from the style image. Below we see three examples of rendering the Golden Gate Bridge in the style of The Starry Night.
From left to right, `STYLE_SCALE` is 2.0, 1.0, and 0.5.

<div align="center">
<img src="https://raw.githubusercontent.com/jcjohnson/neural-style/master/examples/outputs/golden_gate_starry_scale2.png" height=175px>
<img src="https://raw.githubusercontent.com/jcjohnson/neural-style/master/examples/outputs/golden_gate_starry_scale1.png" height=175px>
<img src="https://raw.githubusercontent.com/jcjohnson/neural-style/master/examples/outputs/golden_gate_starry_scale05.png" height=175px>
</div>

# Edit the rendering script to use the new image
1. You should already have the **render-512.sh** script open in a text editor
    - if not, review the steps in [Choosing Content and Style](https://github.com/skinjester/visual-strategies/wiki/Choosing-content-and-style) 

2. Look for the lines in the script stating:
```shell
# Parameters
STYLE_WEIGHT=12e3    # default = 5e2 | range 1e0 (1) - 10e5 (10000) 
CONTENT_WEIGHT=3e3  # default = 5e0 | range 1e0 (1) - 10e5 (10000) 
STYLE_SCALE=0.7     # default = 1.0 | range 0.1 - 2.0
```

3. Change any of these values in the script. For example, you might type:
```shell
# Parameters
STYLE_WEIGHT=5e3    # default = 5e2 | range 1e0 (1) - 10e5 (10000) 
CONTENT_WEIGHT=2e0  # default = 5e0 | range 1e0 (1) - 10e5 (10000) 
STYLE_SCALE=1.2     # default = 1.0 | range 0.1 - 2.0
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

# Changing the parameters completed
You are now ready to [Manipulate the input pictures]()
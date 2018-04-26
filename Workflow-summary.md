# Summary
1. Any changes made locally (on your Desktop) must be uploaded to the server in order to render them and generate output. 
2. Any output from the server should be downloaded to your Desktop for storage and review.
3. Whenever content on the server has changed (a file has been uploaded, a rendering has completed) you must refresh the file listing in FileZilla to view the changes.
 
# There are two user folders:
Your **local user folder** is your primary workspace. In it you can view, edit and create new files.
- Whenever you make changes to this **local user folder**, you must upload those changes to the **remote user folder** where they are managed by the server.

The **remote user folder** contains information the server needs to render images. It also contains temporary folders where output from each rendering job is stored.
- It is recommended that you download these temporary output folders to your Desktop so you don't lose anything.
- Once they are on the Desktop, you may want to give these folders more descriptive names.

Within either user folder there are three folders and a couple of files.
- **pictures:** contains Content and Style images. Several samples are provided to get you started
- **temp:** contains rendered output
- **etc:** ignore
- **render-512.sh:** this script renders 512px images (measured on the long side)
- **render-2048.sh:** this script renders 2048px images (measured on the long side) 

# You work with 2 different kinds of files; images and scripts.

## Images
- Content images
- Style images

## Scripts
Here is the **render-512.sh** script. It's just a macro to automate neural-style processing. Scripts are opened in a text editor. Your OS will default to its built-in text editor if you haven't previously installed a different one. Most of this script doesn't need to be touched. The values of interest are here:

```shell
# Replace this with the filename of your content image
CONTENT_IMAGE=content-1.jpg

# Replace this with the filename of your style image
STYLE_IMAGE=style-basket.jpg

# Parameters
STYLE_WEIGHT=12e3   # default = 5e2 | range 1e0 (1) - 10e5 (10000) 
CONTENT_WEIGHT=3e3  # default = 5e0 | range 1e0 (1) - 10e5 (10000) 
STYLE_SCALE=0.7     # default = 1.0 | range 0.1 - 2.0
```

Here is a full listing of the script for comparison:
 
```shell
#!/bin/bash
# Welcome to Visual Strategies for Neural Artistic Style Transfer!
# This script automates setup and rendering of neural style transfer imagery

# Replace this with the filename of your content image
CONTENT_IMAGE=content-1.jpg

# Replace this with the filename of your style image
STYLE_IMAGE=style-basket.jpg

# Parameters
STYLE_WEIGHT=12e3   # default = 5e2 | range 1e0 (1) - 10e5 (10000) 
CONTENT_WEIGHT=3e3  # default = 5e0 | range 1e0 (1) - 10e5 (10000) 
STYLE_SCALE=0.7     # default = 1.0 | range 0.1 - 2.0

# Housekeeping
USER_NAME=dev
GPU_ID=0
SCRIPT_NAME=`basename "$0"`
IMAGE_PATH=./pictures/
ETC=./etc/
NEURALSTYLE=../../neural-style/
OUTPUT_PATHNAME=temp
number=0

# Generate output filename
while test -e "$ETC$suffix${SCRIPT_NAME%.*}"; do
    (( ++number ))
    suffix="$( printf -- '%02d-' "$number" )"
done
OUTPUT_PATH=./$suffix$OUTPUT_PATHNAME/
OUTPUT_FILENAME="$suffix${SCRIPT_NAME%.*}"
OUTPUT_IMAGE=${OUTPUT_FILENAME%.*}.png
touch "$ETC$OUTPUT_FILENAME"

if [ -d "$OUTPUT_PATH" ]; then
      echo 'directory exists'
    else
      mkdir $OUTPUT_PATH
fi

printf "**** user:%s GPU:%s path:%s rendering:%s\n" $USER_NAME $GPU_ID $OUTPUT_PATH ${OUTPUT_FILENAME%.*} 

th ${NEURALSTYLE}neural_style.lua \
  -content_image $IMAGE_PATH$CONTENT_IMAGE \
  -style_image $IMAGE_PATH$STYLE_IMAGE \
  -output_image $OUTPUT_PATH$OUTPUT_IMAGE \
  -proto_file ${NEURALSTYLE}models/VGG_ILSVRC_19_layers_deploy.prototxt \
  -model_file ${NEURALSTYLE}models/VGG_ILSVRC_19_layers.caffemodel \
  -init image \
  -style_scale $STYLE_SCALE \
  -print_iter 100 \
  -content_weight $CONTENT_WEIGHT \
  -style_weight $STYLE_WEIGHT \
  -image_size 512 \
  -tv_weight 0 \
  -normalize_gradients \
  -backend cudnn -cudnn_autotune \
  -gpu $GPU_ID \

printf "**** user:%s path:%s finished:%s\n" $USER_NAME $OUTPUT_PATH ${OUTPUT_FILENAME%.*} 
```

# Rendering is initiated from the Terminal window
1. Go to the Terminal window
<img src="https://github.com/skinjester/visual-strategies/blob/master/cli-ui-1.png" vspace="16"/> 

1. **Click** anywhere inside the Terminal window to make it active
2. **Type** this command and press **Enter**  
```shell
./render-512.sh
```

# Transferring output from the server to the Desktop
We use FileZilla to transfer the output from the server to the Desktop where we can store it and more easily view it. The output of the server is volatile and goes away when the server is shutdown, so anything you want to keep must be downloaded to your laptop. 

1. In the right-panel click on your user folder
2. Press the **F5** key to refresh the file listing (every time changes have been made to the server, we must refresh the view so that FileZilla knows to update the listing) 
3. **Select** the **temp** folder inside your user folder
4. **Right-click > Download** the **temp** folder to your Desktop
    - you can also drag the **temp** folder into the lower-left panel

The temp folder will appear on your Desktop shortly. Open it and view the files within. You will notice that several images have been rendered.
- **render-512.png:** this is the fully rendered image after 1000 iterations of _neural-style_
- **render-512_###.png:** these are the intermediate results, saved every 100 iterations

# FileZilla Left & Right panels
- Folders and files on your laptop are shown in the left-panel
- Folders and files on the server are shown in the right-panel

## macOS
<img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-macos1.png" vspace="16"/>

## Windows
<img src="https://github.com/skinjester/visual-strategies/blob/master/filezilla-windows.png" vspace="16"/>

1. In the right-panel click on your user folder
2. Press the **F5** key to refresh the file listing (every time changes have been made to the server, we must refresh the view so that FileZilla knows to update the listing) 
3. **Select** the **temp** folder inside your user folder
4. **Right-click > Download** the **temp** folder to your Desktop
    - you can also drag the **temp** folder into the lower-left panel

The temp folder will appear on your Desktop shortly. Open it and view the files within. You will notice that several images have been rendered.
- **render-512.png:** this is the fully rendered image after 1000 iterations of _neural-style_
- **render-512_###.png:** these are the intermediate results, saved every 100 iterations

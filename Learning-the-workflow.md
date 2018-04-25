The idea behind this workflow is that any changes made locally (on the Desktop) must be uploaded to the server in order to render them and see the outcome. 
 
There are two user folders:
1. Your **local user folder** is your primary workspace. In it you can view, edit and create new files. Whenever you make changes to the local user folder, you must upload those changes to the remote user folder where they are managed by the server.
2. The **remote user folder** contains information the server needs to render images. It also contains temporary folders where output from each rendering job is stored. It is recommended that you download these temporary output folders to your desktop so you don't lose anything. Once they are on the Desktop, you may want to give these folders more descriptive names.

Inside this user folder you will see 3 folders and a couple of files.
- **pictures:** contains Content and Style images. Several samples are provided to get you started.
- **temp:** contains rendered output. At the moment, this is empty as we haven't yet rendered anything.
- **etc:** ignore
- **render-512.sh:** this script renders 512px images (measured on the long side)
- **render-2048.sh:** this script renders 2048px images (measured on the long side) 

You will be working with 2 different kinds of files; images and scripts.
Images:
- Content images
- Style images

I've provided content and style image samples to help get you started.

Scripts:
- render-512.sh



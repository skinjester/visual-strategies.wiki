# Welcome to Visual Strategies for Neural Artistic Style Transfer

## Requirements: ##
* Laptop running Windows or MacOS
* A camera (phone or laptop camera ok)
* A way to transfer image files from your camera to your laptop
* Image editing software (any suitable application you are comfortable with, mobile apps are also fine)
* 5-6 personal images to get started with

## Background ##
Neural artistic style transfer is a method for repainting images in the style of other images using a neural network. The algorithm is computationally intensive because it must be run about a thousand times to produce a decent picture. The bigger the picture, the longer this takes. In order to create rapidly, we'll run these computations on a remote server. Here you will find instructions how to setup your laptop to connect with this server. After getting set up, we'll be able to transfer image files (JPG, PNG) back and forth and send instructions to the machine to make artworks.

The [neural-style code](https://github.com/jcjohnson/neural-style) was written by Justin Johnson, a PhD student in the Stanford Vision Lab. His work implements ideas described in the foundational paper, [A Neural Algorithm of Artistic Style](https://arxiv.org/abs/1508.06576) (Gatys, Ecker, Bethge, 1993). The "AI" for this workshop runs on an Amazon EC2 P3 server. This configuration is specific to this workshop and will only work for the time you're here. Ask me how to replicate this process at home if you're interested.

## Getting Started ##
The server needs 3 inputs before it can paint:
1. A content image - this is the image to be styled
2. A style image - the neural net takes its stylistic cues from this image 
3. A rendering script - when executed, this starts the rendering process

Let's configure a workspace on our laptops to connect with the server. There are 2 types of interfaces we'll create. One for transferring files, and the other for running render scripts. By the way, no programming experience is required. I've already written the render scripts, but you will need to edit them to use filenames of your own pictures.

## Create the Command Line Interface (CLI) ##
The CLI is used to execute rendering scripts on the server. 

### MacOS ###
Save this file to your home directory (the one with your name on Mac):

[synthetic_rsa.pem](http://skinjester.com/workshop/synthetic_rsa.pem)

![](https://github.com/skinjester/visual-strategies/blob/master/screen1.png)

![](https://github.com/skinjester/visual-strategies/blob/master/screen2a.png)

Open a Terminal window and paste this in:

`chmod 400 synthetic_rsa.pem`

![](https://github.com/skinjester/visual-strategies/blob/master/screen3.png)

Hit "enter"/"return".

Then paste this in:

`ssh -i "synthetic_rsa.pem" ubuntu@ec2-35-165-117-80.us-west-2.compute.amazonaws.com`

Some stuff should appear immediately and your terminal should look like this:

![](https://github.com/skinjester/visual-strategies/blob/master/screen4.png)

The CLI is used to execute rendering scripts on the server.


## Create the Graphical User Interface (GUI)
The GUI is used to copy files to and from the server. The type of files we'll be transferring are text files (our rendering scripts) and images.

Open Forklift.

Connect to server (command+K).

Paste this in the "Server" field:

`ec2-35-165-117-80.us-west-2.compute.amazonaws.com`

![](https://github.com/skinjester/visual-strategies/blob/master/screen6.png)

In the "Username" field, enter the username from your card handout.

Hit "Connect".

Forklift should now look like this:

![](https://github.com/skinjester/visual-strategies/blob/master/screen7.png)

How to convey the basic idea how Forklift works:
- 2 panels  
- one panel shows the files on the server  
- one panel shows the files on your computer  
- files from your desktop or the Finder can be dragged into either panel  
- files can be dragged between panels  
- files can be previewed by pressing spacebar  
- files can be opened by double clicking on them
 
~~## Setup~~
~~[TO-DO] Each participant is assigned a username on arrival. Each EC2 server hosts 4-8 users. That's not setup yet, so I need to describe access for the root user~~

~~Each participant is assigned 2 GPU's on an EC2 server running in the cloud~~


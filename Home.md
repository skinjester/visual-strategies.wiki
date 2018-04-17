# Welcome to Visual Strategies for Neural Artistic Style Transfer

## Background ##
Neural artistic style transfer is a method for repainting images in the style of other images using a neural network. The algorithm is computationally intensive. The computer paints images progressively, pixel by pixel, building images from it's internal representationsThe bigger the image, the longer this takes. In order to create rapidly, we run the computations on a remote server. We'll log in to this server on our laptops and will transfer files and instructions to the machine to make artworks.

The [neural-style code](https://github.com/jcjohnson/neural-style) was written by Justin Johnson, a PhD student in the Stanford Vision Lab. His work implements ideas described in the foundational paper, A Neural Algorithm of Artistic Style (Gatys, Ecker, Bethge, 1993) 

are based on the steps outlined in [jcjohnson's neural-style repo](https://github.com/jcjohnson/neural-style).

The AI for this workshop runs on an Amazon EC2 GPU server.

This setup is specific to this workshop and will only work for the two hours you're here. Ask me how to replicate this process at home at the end of the workshop if you're interested.

## Requirements: ##
* Laptop running Windows or MacOS
* A camera (phone or laptop camera ok)
* Image editing software (any suitable application you are comfortable with, mobile apps are also fine)
* 5-6 sample images 



## Getting Started ##
We'll use our laptops to organize our template images before having the AI paint new ones for us.
Painting images is accomplished by running scripts on the server. I've provided basic scripts for you to edit [edit in what? how?] and will show you how to run those scripts. First let's create the user interface.

## Create the Command Line Interface (CLI) ##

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


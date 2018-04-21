# Welcome to Visual Strategies for Neural Artistic Style Transfer

## Requirements: ##
* Laptop running Windows or MacOS
* A camera (phone or laptop camera ok)
* A way to transfer image files from your camera to your laptop
* Image editing software (any suitable application you are comfortable with, mobile apps are also fine)
* 5-6 personal images to get started with

## Background ##
Neural artistic style transfer is a method for repainting images in the style of other images using a neural network. The algorithm is computationally intensive because it must be run about a thousand times to produce a decent picture. The bigger the picture, the longer this takes. In order to create rapidly, we'll run these computations on a remote server.

The [neural-style code](https://github.com/jcjohnson/neural-style) was written by Justin Johnson, a PhD student in the Stanford Vision Lab. His work implements ideas described in the foundational paper, [A Neural Algorithm of Artistic Style](https://arxiv.org/abs/1508.06576) (Gatys, Ecker, Bethge, 1993). The "AI" for this workshop runs on an Amazon EC2 P3 server. This configuration is specific to this workshop and will only work for the time you're here. Ask me how to replicate this process at home if you're interested.

## Getting Started ##
The server needs 3 inputs before it can paint:
1. A content image - this is the image to be styled
2. A style image - the neural net takes its stylistic cues from this image 
3. A render script - when executed, this starts the rendering process

Let's configure a workspace on our laptops to connect with the server. We'll need a way to transfer files, and we also need a way to run scripts. By the way, no programming experience is required. I've already written the render scripts, but you will need to edit them to use filenames of your own pictures.

## Setup
[Setup for macOS](https://github.com/skinjester/visual-strategies/wiki/Setup-for-macOS)    
[Setup for Windows](https://github.com/skinjester/visual-strategies/wiki/Setup-for-Windows)     

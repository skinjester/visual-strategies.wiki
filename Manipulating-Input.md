To understand how image editing can bias our outcomes, let's take a brief look at how style transfer exploits the properties of a neural network to make images

# Neural networks understand images as layers
<img src="https://github.com/skinjester/visual-strategies/blob/master/neural-layers.png" vspace="16"/>

- **Lower layers** of the network understand simple details like edges, gradients and textures
- **Higher layers** of the network understand increasingly complex features that we recognize as parts of objects

Neural-style synthesizes new images by correlating the lower level representation of the Style image (edges, textures) with the higher level representation of the Content image.

<img src="https://github.com/skinjester/visual-strategies/blob/master/style-transfer-example.png" vspace="16"/>



In which we talk about how to edit the input to bias the outcome neural-style arrives at.

# Manipulating Input completed
You are now ready to explore [High-resolution output](https://github.com/skinjester/visual-strategies/wiki/High-Resolution-output)
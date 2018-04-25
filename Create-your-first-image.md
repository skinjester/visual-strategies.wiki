# Hello World
We will run the `render-512.sh` rendering script using the default **Content** and **Style** images. In other words, we will create a new image where `content-1.jpg` is redrawn in the style of `style-basket.jpg`

content-1.jpg | style-basket.jpg
:-------------------------:|:-------------------------:
<img src="https://github.com/skinjester/visual-strategies/blob/master/content-1.jpg" width='320' vspace="16"/>  |  <img src="https://github.com/skinjester/visual-strategies/blob/master/style-basket.jpg" width='320' vspace="16"/>

# Go to the Terminal
<img src="https://github.com/skinjester/visual-strategies/blob/master/cli-ui-1.png" vspace="16"/> 

1. **Click** anywhere inside the Terminal window to make it active
2. **Type** this command:
```shell
./render-512.sh
```
# The rendering process begins
<img src="https://github.com/skinjester/visual-strategies/blob/master/cli-ui-1.png" vspace="16"/> 

After a moment, the readout fills with details from the neural-style program while it runs. The rendering process should finish in about a minute.

## What the Terminal readout shows
<img src="https://github.com/skinjester/visual-strategies/blob/master/rendering-iterations.png" vspace="16"/>

Style transfer imagery isn't painted all at once. The neural-style algorithm actually runs repeatedly to synthesize a new picture. The readout in the console shows, among other things, how many times neural-style has iterated. When the number of iterations reaches 1000, its finished.

## Viewing the output

The script you've been running to produce images renders them at 512 pixels (measured on the long side). This is a good size to experiment with since it renders quickly, but larger resolutions are possible.

To render images at 2048 pixels, simply use the **render-2048.sh** script. To run this script, go to the Terminal window and type:

```
./render-2048.sh
```

# But, it looks different
Neural style transfer is resolution-specific. The parameters don't necessarily behave the same way at 2048px as they do at 512px.

render-512.sh | render-2048.sh
:-------------------------:|:-------------------------:
<img src="https://github.com/skinjester/visual-strategies/blob/master/render-512.png" width='320' vspace="16"/>  |  <img src="https://github.com/skinjester/visual-strategies/blob/master/render-2048.png" width='320' vspace="16"/>

These images are clearly similar, but the 2048px isn't as well defined. The styling feels looser. This is because although the features of the content and style image haven't changed, the size of the features has. There are more pixels in the larger features, and this throws off the content weight, style weight and style scale values.

You may find that you prefer the larger output. Neither of these outcomes is right or wrong. However, if you are trying to match earlier results you'll probably need to explore some new values to make it look the way you want.

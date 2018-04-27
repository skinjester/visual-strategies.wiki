The script you've been running to produce images renders them at 512 pixels (measured on the long side). This is a good size to experiment with since it renders quickly, but larger resolutions are also possible.

To render images at 2048 pixels, simply use the **render-2048.sh** script. To run this script, go to the Terminal window and type:

```
./render-2048.sh
```

# It takes longer
By comparision to your 512px renders which take about a minute to complete on a single [GPU](https://github.com/skinjester/visual-strategies/wiki/Definitions), these larger renderings take about 5 minutes, using 4 GPU's. The computational requirements are non-trivial. Rendering at 2048px on a standard laptop might take a day or more(!)

# It looks different
Neural style transfer is resolution-specific. The parameters don't necessarily behave the same way at 2048px as they do at 512px.

```
STYLE_WEIGHT=8e3
CONTENT_WEIGHT=2e3
STYLE_SCALE=0.7
```

render-512.sh | render-2048.sh
:-------------------------:|:-------------------------:
<img src="https://github.com/skinjester/visual-strategies/blob/master/render-512.png" width='320' vspace="16"/>  |  <img src="https://github.com/skinjester/visual-strategies/blob/master/render-2048.png" width='320' vspace="16"/>

These images are clearly similar, but the 2048px isn't as well defined. The styling feels looser. This is Although the features of the content and style image haven't changed, the size of the features has. There are more pixels in the larger features, and this throws off the content weight, style weight and style scale values.

You may find that you prefer the results in the larger output. Neither outcome is right or wrong. However, if you are trying to match earlier results you'll probably need to explore some new values to make it look the way you want.

# The size of the style image determines your maximum resolution
You can render at any resolution the hardware is capable of, but the resolution of your style image determines the maximum resolution. Rendering images larger than your style image doesn't necessarily look bad, but details become softer than they might ordinarily be due to scaling issues.

# The ultimate size
The maximum rendering size is determined by your available hardware. Even on the supercomputer we're using, the maximum rendering size is limited to about 3600px using the method we're learning about. At this maximum size, the computer will sometimes run out of memory in mid-render. There are many variations of this algorithm however, some are specialized for rendering really large, some are specialized for real time rendering, and others are specialized for video processing. 



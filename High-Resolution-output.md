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


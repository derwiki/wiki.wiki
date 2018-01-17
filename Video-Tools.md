# Video Tools

### Create video from stills
```
ffmpeg -framerate 6 -start_number 8225 -i 1D8A%04d.jpg -c:v libx264 -vf scale=2560:1600 -pix_fmt yuv420p out.mp4
```

### `.mov` to `.gif`
```
ffmpeg -i lyft-subscription-reactivate-button.mov -pix_fmt rgb24 lyft-subscription-reactivate-button.gif
```
# Video Tools

### Create video from stills
```
ffmpeg -framerate 5 -start_number 46 -i DSC_%04d.jpg -c:v libx264 -r 30 -pix_fmt yuv420p out.mp4
```

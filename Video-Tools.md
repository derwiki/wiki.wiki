# Video Tools

### Create video from stills
```
ffmpeg -framerate 6 -start_number 8225 -i 1D8A%04d.jpg -c:v libx264 -vf scale=2560:1600 -pix_fmt yuv420p out.mp4
```

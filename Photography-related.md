## Image enhancement
```
convert -auto-gamma -auto-level -normalize original.jpg improved.jpg
convert -enhance -equalize -contrast image.jpg image_enhanced.jpg
```

## Video from stills
Useful for creating timelapses.
```
ffmpeg -framerate 24 -pattern_type glob -i '1D8A8*.jpg' -vf scale=1080:-1 output.mp4

mencoder -nosound -ovc lavc -lavcopts vcodec=mjpeg -o $filename -mf type=jpeg:fps=24 -vf scale=2560:1440 mf://*.jpg
```
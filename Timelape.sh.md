```bash
#!/bin/bash                                                                                                                                                                                    
                                                                                   
#mencoder -endpos 00:01:40 -audiofile $2 $1 -o $3 -ovc copy -oac copy              
function add_audio()                                                            
{                                                                               
  #$1 is video input                                                            
  #$2 is audio input                                                            
  #$3 is combined output                                                        
  # http://blog.nguyenvq.com/2011/02/26/split-cut-or-sample-a-video-file-on-the-command-line/
  mencoder -audiofile $2 $1 -o $3 -ovc copy -oac copy                           
}                                                                               
                                                                                
function join_silent()                                                          
{                                                                               
  filename="timelapse-`ls -l *.jpg`.avi"                                        
  mencoder -nosound -ovc lavc -lavcopts vcodec=mjpeg -o $filename \             
           -mf type=jpeg:fps=20 -vf scale=2560:1440 mf://*.jpg                  
}                                                                               
                                                                                
function capture()                                                              
{                                                                               
  gphoto2 -I 15 --capture-image-and-download --filename="%Y%m%d%H%M%S.jpg"         
}
```

To install `mjpeg` on OS X, run `brew install mjpegtools`.
    ffmpeg -f image2 -pattern_type sequence -start_number 1 -r 30 -i "image (%d).jpg" -c:v h264 -q:v 1 timelapse.mp4
    ffmpeg -i timelapse.mp4 "Run Amok Cropped.mp3" -vf "fade=t=in:0:2, fade=t=out:st=101:103" -o timelapse_fade.mp4

Cropping Audio

http://stackoverflow.com/questions/20295398/ffmpeg-clip-audio-interval-with-starting-and-end-time
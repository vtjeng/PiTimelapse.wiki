## `ffmpeg`

Combining frames to video

    ffmpeg -f image2 -pattern_type sequence -start_number 1 -r 30 -i "image (%d).jpg" -c:v h264 -q:v 1 timelapse.mp4

[Fading video](https://ffmpeg.org/ffmpeg-filters.html#toc-fade). It's best to fade with frames rather than with time - I never managed to get fading with frames to work.

    ffmpeg -i video.mp4 -vf "fade=in:0:25, fade=out:975:25" -o video_faded.mp4
    // this example takes a 1000-frame video and fades in and out the first and last 25 frames.

Combining Audio and Video

    ffmpeg -i video.mp4 audio.mp3 -o video_with_audio.mp4

[Cropping Audio](http://stackoverflow.com/questions/20295398/ffmpeg-clip-audio-interval-with-starting-and-end-time)

## [Image Magick](http://www.imagemagick.org/)

[Captioning Images](http://www.imagemagick.org/Usage/text/#caption). Can be done with Mathematica, but it's ridiculously slow! I'm trying out Image Magick so I can iterate faster.

## [OpenCV] (http://opencv.org/)

[Finding the difference between images](http://stackoverflow.com/questions/4196453/simple-and-fast-method-to-compare-images-for-similarity). Again, possible but rather slow in Mathematica.


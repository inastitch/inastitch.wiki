## Test ``inartpsend``
Send a test stream with *gstreamer*:

    gst-launch-1.0 videotestsrc ! jpegenc ! fdsink | inartpsend -v --no-ts --isMode1 --width 320 --height 240

Receive test stream with *gstreamer*:

    gst-launch-1.0 udpsrc port=5000 ! application/x-rtp,encoding-name=JPEG,payload=26 ! rtpjpegdepay ! jpegdec ! fpsdisplaysink sync=false text-overlay=true

## Use three V4L camera inputs for ``inastitch``
Send webcam streams with *gstreamer*:

    # center
    gst-launch-1.0 -e v4l2src device=/dev/video0 ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! fdsink | inartpsend -v --nos --width 640 --height 480 --out-port 5000
    # left
    gst-launch-1.0 -e v4l2src device=/dev/video2 ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! fdsink | inartpsend -v --nos --width 640 --height 480 --out-port 5001
    # right
    gst-launch-1.0 -e v4l2src device=/dev/video4 ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! fdsink | inartpsend -v --nos --width 640 --height 480 --out-port 5002

    # if you only have two camera, send a dummy stream for the third one
    gst-launch-1.0 videotestsrc pattern=snow ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! fdsink | inartpsend -v --no-ts isMode1 --width 640 --height 480 --out-port 5002

Receive stream with *inastitch*:

    inastitch --in-matrix inastitch/static/inastitch_matrix.json --in-port0 5000 --in-port1 5001 --in-port2 5002 --fps-limit 30
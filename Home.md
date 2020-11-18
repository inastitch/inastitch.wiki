## Test ``inartpsend``
Send a test stream with *gstreamer*:

    gst-launch-1.0 videotestsrc ! jpegenc ! fdsink | inartpsend -v --no-ts --isMode1 --width 320 --height 240

Receive test stream with *gstreamer*:

    gst-launch-1.0 udpsrc port=5000 ! application/x-rtp,encoding-name=JPEG,payload=26 ! rtpjpegdepay ! jpegdec ! fpsdisplaysink sync=false text-overlay=true
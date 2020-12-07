## Test ``inartpsend``
Send a test stream with *gstreamer*:

    # simple version (will produce as many frames as the CPU can)
    gst-launch-1.0 videotestsrc ! jpegenc ! fdsink | inartpsend --jpeg-mode1 --width 320 --height 240

    # detailed version (limited to 30fps)
    gst-launch-1.0 videotestsrc pattern=snow is-live=true ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! fdsink | inartpsend --jpeg-mode1 --width 640 --height 480 --out-addr 127.0.0.1 --out-port 5000

Receive test stream with *gstreamer*:

    gst-launch-1.0 udpsrc port=5000 ! application/x-rtp,encoding-name=JPEG,payload=26 ! rtpjpegdepay ! jpegdec ! fpsdisplaysink sync=false text-overlay=true

## Use three V4L camera inputs for ``inastitch``
Send webcam streams with *gstreamer*:

    # center
    gst-launch-1.0 -e v4l2src device=/dev/video0 ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! fdsink | inartpsend --local-ts --width 640 --height 480 --out-port 5000
    # left
    gst-launch-1.0 -e v4l2src device=/dev/video2 ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! fdsink | inartpsend --local-ts --width 640 --height 480 --out-port 5001
    # right
    gst-launch-1.0 -e v4l2src device=/dev/video4 ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! fdsink | inartpsend --local-ts --width 640 --height 480 --out-port 5002

    # if you only have two camera, send a dummy stream for the third one
    gst-launch-1.0 videotestsrc pattern=snow ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! fdsink | inartpsend --jpeg-mode1 --local-ts --width 640 --height 480 --out-port 5002

Receive stream with *inastitch*:

    inastitch --in-matrix inastitch/static/inastitch_matrix.json --in-port0 5000 --in-port1 5001 --in-port2 5002 --fps-limit 30

## Export variable framerate ``inastitch`` output
In order to write ``inastitch`` output to a file, use the command-line option ``--out-file output.mjpeg``. ``inastitch`` will write an MJPEG file along with a PTS file ``output.mjpeg.pts`` containing the timecode of each frame.

    # 1. Convert MJPEG to H264
    # output.mjpeg = simple concatenation of JPEG images
    # output.h264  = simple concatenation of H264 "NAL unit" (= frame)
    # (both formats do not contain framerate or timecode information)
    ffmpeg -i output.mjpeg output.h264

    # 2. Add timecodes to video into an MKV container
    mkvmerge --timestamps 0:output.mjpeg.pts output.h264 -o output.mkv

    # 3. Playback
    ffplay output.mkv

## Process live output with ``gst-launch``
``inastitch`` writes its output to an MJPEG video file. This output filepath can be replaced with a *named pipe* and redirected to ``gst-launch``:

    # Create a new named pipe
    mkfifo output-pipe

    # Listen on this pipe with gstreamer
    cat < output-pipe | gst-launch-1.0 fdsrc ! jpegparse ! jpegdec ! fpsdisplaysink sync=false text-overlay=true

    # Start inastitch and write to pipe
    inastitch --fps-limit 30 --out-file output-pipe
# WSRKinect - WSRMicro (Client)

SARAH v3.0 introduce a big refactoring to scale from 1 to N input/output.

![Architecture v3.x](https://dl.dropboxusercontent.com/u/255810/Encausse.net/Sarah/V3KinectArchi.jpg)

## Speech Recognition

All available audio input are wrapped by WSRSpeechEngine. WSRMicro use default audio device. In contrary, WSRKinect will initialized all Kinect.

### File Server 

The File Server will monitor a given /audio folder for files to recognize in a délicated engine. HTTP Engine can also receive upload to store in this folder to be recognized

### RTP Server

The RTP Server listen to incoming audio to recognize other the network. Audio can be streamed from one Windows Kinect to an other using ffmpeg:

    ffmpeg  -f dshow  -i audio="Réseau de microphones (Kinect U"   -ar 16000 -acodec pcm_s16le -f rtp rtp://127.0.0.1:7887

It should works from Raspberry Pi Streaming using the right commande line.

## Kinect

A KinectSensor wrap and dispath all frames to asynchronous tasks triggered every N milliseconds. The WebSocket server is only streaming the main sensor.

Each Kinect sensor is also bind to a GUI WSRCamera that can be open from contextual menu. 

### WSRDepth

A motion sensor that will be trigger a StandBy mode after a given time of innactivity. The StandBy mode stop other execution mode.

### WSRColor

Compute most prominent color of a color frame. Send it to server every N milliseconds. Can be use to trigger HUE Plugin.

### WSRQRCode

Seek for QRCode in color frame every N milliseconds. Send URI using HTTP Request or vocalize text.

### WSRGesture

Check all gestures described in plugins/*.gesture then fire HTTP Request. The recognition is skipped if the skeleton is messed up.

Keep also track of head position and user height.

### WSRFace

There is 2 independant running task
- Detection: find where are the faces
- Recognition: try to match trained faces

The recognition task keep track of seen faces. An HTTP request is sent for each changes

### WSRCamera

![WSRCamera](https://dl.dropboxusercontent.com/u/255810/Encausse.net/Sarah/devdiarie_v3.jpg)

### WebSocket Server


# WSRNodeJS (Server)
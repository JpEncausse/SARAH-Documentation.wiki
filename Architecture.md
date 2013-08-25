# WSRKinect - WSRMicro (Client)

SARAH v3.0 introduce a big refactoring to scale from 1 to N input/output.

![Architecture v3.x](https://dl.dropboxusercontent.com/u/255810/Encausse.net/Sarah/V3KinectArchi.jpg)

## Speech Recognition

All available audio input are wrapped by WSRSpeechEngine. WSRMicro use default audio device. In contrary, WSRKinect will initialized all Kinect.

### File Server 

The File Server will monitor a given /audio folder for files to recognize in a délicated engine. HTTP Engine can also receive upload to store in this folder to be recognized


## Kinect
.

# WSRNodeJS (Server)
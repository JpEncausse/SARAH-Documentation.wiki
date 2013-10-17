# Wiki of S.A.R.A.H.

The Framework [S.A.R.A.H.](http://encausse.net/s-a-r-a-h) is an Home Automation project to connect Internet of Things and bring SciFi to House like TV Show: Eureka.

**Getting Involved ?**
* To contribute on this Wiki Send an email to <sarah.project@encausse.net>
* Talk about S.A.R.A.H. every where
* Make new [cool plugins](http://dl.dropboxusercontent.com/u/255810/Encausse.net/Sarah/plugins/index.html)
* Have fun !

## Getting Started

* [Installation](https://github.com/JpEncausse/SARAH-Documentation/wiki/Installation)
* [Microphone](https://github.com/JpEncausse/SARAH-Documentation/wiki/Microphone)
* [Voice TTS](https://github.com/JpEncausse/SARAH-Documentation/wiki/Voice-TTS)
* [AppStore & Plugins] (https://github.com/JpEncausse/SARAH-Documentation/wiki/AppStore & Plugins)
* [Client vs Server](https://github.com/JpEncausse/SARAH-Documentation/wiki/Client---Server)

## Plugins

Several plugins are already available (thanks to the community). They can be built using XML and JavaScript.

### JavaScript API

To build a plugin you need to have some JavaScript skills. Below you'll find some details regarding the API (_to be completed_) :
* [SARAH.speak()](https://github.com/JpEncausse/SARAH-Documentation/wiki/JavaScript-API#wiki-SARAH_speak) : SARAH will say a sentence
* SARAH.shutUp() : stop speaking
* SARAH.play("File.mp3") : play a MP3 file
* SARAH.pause("File.mp3") : stop playing the MP3 file
* SARAH.face() : start/stop/train face recognition
* SARAH.gesture() : start/stop gesture recognition
* SARAH.keyText() : Text to type
* SARAH.runApp() : Application path to run and parameters
* SARAH.activate() : Application to put foreground
* SARAH.run() : Run script with given data
* SARAH.call() : Like 'run' but without rule dispatch
* SARAH.remote() : Run client remote commande (play, pause, …)
* SARAH.last() : Run latest script again (from v2.8)
* SARAH.exists() : Check if module/phantom exists (from v2.8)

## Technical details

* [Requirement](https://github.com/JpEncausse/SARAH-Documentation/wiki/Requirement)
* [Architecture](https://github.com/JpEncausse/SARAH-Documentation/wiki/Architecture)
* WSRCamera
* [FAQ](https://github.com/JpEncausse/SARAH-Documentation/wiki/FAQ)

## Server API (NodeJS)

* Plugin Architecture
* [SARAH Singleton](https://github.com/JpEncausse/SARAH-Documentation/wiki/SARAH-Singleton)
* Rule Engine
* Technical Plugin

## Client API (C#)

* [Voice Recognition](https://github.com/JpEncausse/SARAH-Documentation/wiki/Voice-Recognition)
    * [RTP Server](https://github.com/JpEncausse/SARAH-Documentation/wiki/Voice-Recognition#rtp-server)
    * [File Watcher](https://github.com/JpEncausse/SARAH-Documentation/wiki/Voice-Recognition#file-watcher)
* [Kinect](https://github.com/JpEncausse/SARAH-Documentation/wiki/Kinect-API)
    * [Motion Detection](https://github.com/JpEncausse/SARAH-Documentation/wiki/Kinect-API#motion-detection-depth)
    * [Color Management](https://github.com/JpEncausse/SARAH-Documentation/wiki/Kinect-API#color-management)
    * [QRCode Recognition](https://github.com/JpEncausse/SARAH-Documentation/wiki/Kinect-API#qrcode-recognition)
    * [Gesture Recognition](https://github.com/JpEncausse/SARAH-Documentation/wiki/Kinect-API#gesture-recognition)
    * [Facial Recognition](https://github.com/JpEncausse/SARAH-Documentation/wiki/Kinect-API#facial-recognition)
* [WebSocket Server](https://github.com/JpEncausse/SARAH-Documentation/wiki/WebSocket-Server)
* [HTTP Manager](https://github.com/JpEncausse/SARAH-Documentation/wiki/HTTP-Manager)
    * [HTTP Client](https://github.com/JpEncausse/SARAH-Documentation/wiki/HTTP-Manager#http-client)
    * [HTTP Server](https://github.com/JpEncausse/SARAH-Documentation/wiki/HTTP-Manager#http-server)
* [Speaker Manager](https://github.com/JpEncausse/SARAH-Documentation/wiki/Speaker-Manager)

## 3rd Party

### Tools

* [XMLDoc lib](https://github.com/JpEncausse/SARAH-Documentation/wiki/Parsing-XML-file-with-XMLDoc-lib)
* [NFC Watcher](http://encausse.wordpress.com/2013/03/21/le-nfc-pour-piloter-s-a-r-a-h/)
* [Speech2DropVox](http://encausse.wordpress.com/speech2dropbox/)
* [Android Client](https://github.com/BaptisteMarienval/SARAH-Android/tree/master/build) : this is used to transmit the vocal commands to SARAH (the [Kinect SDK 1.8](http://download.microsoft.com/download/E/1/D/E1DEC243-0389-4A23-87BF-F47DE869FC1A/KinectSDK-v1.8-Setup.exe) is required)

### Raspberry-Pi

It's possible to use a Raspberry-Pi with SARAH (_to be completed_) :
* [Debian package](https://plus.google.com/u/0/105669881291779438138/posts/HQ17tsiuyx3) (with NodeJS v0.10.17, the NodeJS part of SARAH v2.9, and the init scripts)
* A [Bash script](https://plus.google.com/u/0/116884866340807817142/posts/3ek5RqfNWib) to download and install the different files for SARAH

### Communities

* [YURI](http://blog.idleman.fr/?p=1788) (embeded SARAH v1.x)

### Demo and Video

Please put vidéo on [Google Plus Community](https://plus.google.com/u/0/communities/105964514508504667709/stream/e937d7e5-d749-4b11-ae5d-3602edbfefea) then link it here or send an email to <sarah.project@encausse.net>

* [SARAH v2.9: 1 year later](https://plus.google.com/u/0/103307507185339634362/posts/NBH9igcALpH)
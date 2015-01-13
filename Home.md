# The official documentation has been moved to [http://wiki.sarah.encausse.net/](http://wiki.sarah.encausse.net/)

.   
.   
.   
.   
.   
.   
.   
.   

# Wiki of S.A.R.A.H.

The Framework [S.A.R.A.H.](http://encausse.net/s-a-r-a-h) is an Home Automation project to connect Internet of Things and bring SciFi to House like TV Show: Eureka.

**Getting Involved ?**
* To contribute on this Wiki Send an email to <sarah.project@encausse.net>
* Talk about S.A.R.A.H. every where
* Make new [cool plugins](http://marketplace.sarah.encausse.net/store)
* Have fun !


## Getting Started

* [Installation and Upgrade](Installation)
* [Microphone](Microphone)
* [Voice TTS](Voice-TTS)
* [AppStore & Plugins] (AppStore & Plugins)
* [Frequently asked questions](FAQ)

## Technical details

* [Requirement](Requirement)
* [Architecture](Architecture)
    * [Client components](Architecture#wsrkinect---wsrmicro-client)
    * [Server components](Architecture#wsrnodejs-server)
    * [Splitting Client vs Server](Client---Server)
* WSRCamera



## Core API

Several plugins are already available (thanks to the community). They can be built using XML (Client API) and JavaScript (Server API).

### Server API (NodeJS)

* [GitHub Repository](https://github.com/JpEncausse/WSRNodeJS)
* [Plugin Architecture](Plugin-Architecture)
   * [Properties](Plugin-Architecture#properties)
   * [Plugin](Plugin-Architecture#javascript)
      * [PhantomJS](Plugin-Architecture#phantomjs)
      * [CRON](Plugin-Architecture#cron)
   * [JavaScript API](JavaScript-API)
      * [Context](JavaScript-API#wiki-context)
      * [Event](JavaScript-API#wiki-event)
      * [AskMe](JavaScript-API#wiki-askme)
      * [Chromeless](JavaScript-API#wiki-chromeless)
* [HTTP Server](HTTP-Server)
   * [Documentation](HTTP-Server#documentation)
   * [Portlets](HTTP-Server#portlets)
   * [ThirdParty page](HTTP-Server#thirdparty-page)
* [Rules Engine] (Rules-Engine)
* [How To](How-To)
   * [Sending an HTTP Request](How-To#wiki-sending-an-http-request)
   * [Scraping with Cheerio or PhantomJS](How-To#wiki-scraping-with-cheerio-or-phantomjs)
   * Rewriting grammar
   * Scheduling actions

### Client API (C#)

* [GitHub Repository](https://github.com/JpEncausse/WSRMacro)
* [Voice Recognition](Voice-Recognition)
    * [RTP Server](Voice-Recognition#rtp-server)
    * [File Watcher](Voice-Recognition#file-watcher)
* [Kinect](Kinect-API)
    * [Motion Detection](Kinect-API#motion-detection-depth)
    * [Color Management](Kinect-API#color-management)
    * [QRCode Recognition](Kinect-API#qrcode-recognition)
    * [Gesture Recognition](Kinect-API#gesture-recognition)
    * [Facial Recognition](Kinect-API#facial-recognition)
* ProfileManager
* [WebSocket Server](WebSocket-Server)
* [HTTP Manager](HTTP-Manager)
    * [HTTP Client](HTTP-Manager#http-client)
    * [HTTP Server](HTTP-Manager#http-server)
* [Speaker Manager](Speaker-Manager)


## 3rd Party

### Tools

* [XMLDoc lib](Parsing-XML-file-with-XMLDoc-lib)
* [NFC Watcher](http://encausse.wordpress.com/2013/03/21/le-nfc-pour-piloter-s-a-r-a-h/)
* [Speech2DropVox](http://encausse.wordpress.com/speech2dropbox/)
* [SARAH Tools](https://plus.google.com/u/0/104777719430841651332/posts/eHEQ1zbUQNT)

### Android

[Android Client](https://play.google.com/store/apps/details?id=net.android.clientsarah) : this is used to transmit the vocal commands to SARAH (the [Kinect SDK 1.8](http://download.microsoft.com/download/E/1/D/E1DEC243-0389-4A23-87BF-F47DE869FC1A/KinectSDK-v1.8-Setup.exe) is required) ([GitHub repository](https://github.com/BaptisteMarienval/SARAH-Android/tree/master/build))


### Raspberry-Pi

It's possible to use a Raspberry-Pi with SARAH (_to be completed_) :
* [Debian package](https://plus.google.com/u/0/105669881291779438138/posts/HQ17tsiuyx3) (with NodeJS v0.10.17, the NodeJS part of SARAH v2.9, and the init scripts)
* A [Bash script](https://plus.google.com/u/0/116884866340807817142/posts/3ek5RqfNWib) to download and install the different files for SARAH


### Communities

* [Live TV on XBMC](https://plus.google.com/104956586053309334473/posts/NkCax4Pvqk7)
* [YURI](http://blog.idleman.fr/?p=1788) (embeded SARAH v1.x)


### Specifications (WIP)

Specifications and Work In Progress about future features

* [SARAH-MarketPlace](SARAH-MarketPlace)



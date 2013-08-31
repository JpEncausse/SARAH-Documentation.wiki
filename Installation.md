Here is a [video tutorial](http://www.youtube.com/watch?v=WHvw1ONyudQ) about getting started SARAH.

## Basic Install

* Install .Net 4.5 Framework
* Donwload and Unzip [SARAH](http://encausse.net/s-a-r-a-h/) (no space in path)
* (optional) [Install a TTS Voice](http://encausse.wordpress.com/2013/05/23/sarah-joshua-jarvis-yuri-et-les-autres/) or use Windows 8 voice
* Run client: WSRMicro (Check icon in windows bar: small house)
* Run server: WSRNodeJS (Check web interface: http://127.0.0.1:8080)

### Kinect

* [Download Kinect SDK and Language pack ](http://www.microsoft.com/en-us/kinectforwindows/develop/developer-downloads.aspx)

Kinect "XBox360" and "for Windows" are compatible. "XBox360" is very cheap, require the USB cable, limited to development.

### Log2Console

* Run as Administrator
* Add UDP Receiver
* Chooser port 9999
* Test with IPv6 or Not



## Troubleshooting

### Check logs

* Client: _bin/{date}.log_
* Server: _script/wsrnode.log_

### Check language

* SARAH is setup for CultureInfo fr-FR and require 
    * a French Operating System 
    * with Kinect language Pack
* For other languages:
    * Update custom.ini
    * Update XML Grammar

### Check process

Press CTRL+SHIFT+ESC to see running process to kill.

Here is a list of port used by SARAH:

| Port          | Description   | Configuration |
| ------------- | ------------- | -----         |
| 8080          | NodeJS Server | custom.ini, custom.prop |
| 8888          | C# Client     | custom.ini, custom.prop |
| 7887          | RTPServer     | custom.ini    |
| 7777          | Websocket     | custom.ini    |
| 9999          | Log2Console   |               |





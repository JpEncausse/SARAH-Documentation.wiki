Here is a [video tutorial](http://www.youtube.com/watch?v=WHvw1ONyudQ) about getting started SARAH.

## Basic Install

* Install .Net 4.5 Framework
* Donwload and Unzip [SARAH](http://encausse.net/s-a-r-a-h/) (no space in path)
* (optional) [Install a TTS Voice](http://encausse.wordpress.com/2013/05/23/sarah-joshua-jarvis-yuri-et-les-autres/) or use Windows 8 voice
* Run client: WSRMicro (Check icon in windows bar: small house)
* Run server: WSRNodeJS (Check web interface: http://127.0.0.1:8080)

### Kinect

* [Download Kinect SDK and Language pack ](http://www.microsoft.com/en-us/kinectforwindows/develop/developer-downloads.aspx)
* Put Kinect in direct line with users. And sound or music source behind.
* User must speak 20db above sound. SARAH match voices (from Users, TV, Radio, ...) not music

Kinect "XBox360" and "for Windows" are compatible. "XBox360" is very cheap, require the USB cable, limited to development.

### Microphone

For better speech recognition try these tweak:

* Choose a [good Microphone](http://encausse.wordpress.com/2013/05/19/thevoice/)
* Play Windows trainning once (no more)
* Increase device level to 80 (not too much)


### Log2Console

* Run as Administrator
* Add UDP Receiver
* Chooser port 9999
* Test with IPv6 or Not


## Troubleshooting

* **Rule n°1**: Don't assume it, Prove it
* **Rule n°2**: When in doubt, Reboot

### Check Install

* Try on clean install 
* Without plugins

### Check Logs

* Client: _bin/{date}.log_
* Server: _script/wsrnode.log_

### Check Language

* SARAH is setup for CultureInfo fr-FR and require 
    * a French Operating System 
    * with Kinect language Pack
* For other languages:
    * Update custom.ini
    * Update XML Grammar

### Check Windows

* Check available record device
* The native windows speech recognition toolbar must not be started

### Check Kinect SDK

The Kinect SDK install demo and sample in start menu and program file. Try these demo to validate Kinect works. If not:

* Check Windows Driver
* Check the green dot AND the power cable

### Check Process

Press CTRL+SHIFT+ESC to see running process to kill.

Here is a list of port used by SARAH:

| Port          | Description   | Configuration |
| ------------- | ------------- | -----         |
| 8080          | NodeJS Server | custom.ini, custom.prop |
| 8888          | C# Client     | custom.ini, custom.prop |
| 7887          | RTPServer     | custom.ini    |
| 7777          | Websocket     | custom.ini    |
| 9999          | Log2Console   |               |

### Ask the Community

Go to [Google+ commmunity ](https://plus.google.com/u/0/communities/105964514508504667709) to ask for help. Remember to specify:

* That you read this page
* The Operating System: Windows 7 or Windows 8
* The version: 32bit or 64bit, French, ...
* The device: Kinect or Not ?



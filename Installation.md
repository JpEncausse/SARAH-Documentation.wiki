Here is a [video tutorial](http://www.youtube.com/watch?v=WHvw1ONyudQ) about getting started SARAH.

* [Basic Install](#basic-install)
* [Upgrade](#upgrade)
* [Troubleshooting](#troubleshooting)

***

<a name="basic-install"></a>
## Basic Install

1. Install [.Net 4.5 Framework](http://www.microsoft.com/fr-fr/download/details.aspx?id=30653)

   for Windows 8.1: install .Net 3.5 too

2. Download and Unzip [SARAH](http://encausse.net/s-a-r-a-h/)   
  ➔ When you'll unzip the SARAH package, you have to make sure to not have any space in the path. For example you can unzip to `C:\SARAH\` but not to `C:\Path with space\SARAH\`

3. (optional) [Install a TTS Voice](http://encausse.wordpress.com/2013/05/23/sarah-joshua-jarvis-yuri-et-les-autres/) or use Windows 8 voice       
  ➔ For French users, the [Virginie voice](http://www.ac-limoges.fr/ia87/spip.php?article315) is very good.   
  ➔ If you have issues with the voices, please see [Voice TTS](https://github.com/JpEncausse/SARAH-Documentation/wiki/Voice-TTS)
4. (optional) Edit the `config.ini` file to define your own settings

5. **Run the server**: double-click the file called `Server_NodeJS.cmd`       
  ➔ a MS-DOS window will open and you can open [http://127.0.0.1:8080](http://127.0.0.1:8080) into your Web browser to check the web interface

6. **Run the client** - several options:       
  ➔ When the client is loaded you'll see a small house icon close to the clock.

  + Microphone: double-click the file called `Client_Microphone.cmd`;
  + Kinect (audio only): double-click the file called `Client_Kinect_Audio.cmd`;
  + Kinect (all features): double-click the file called `Client_Kinect`.

### Kinect

The Kinect is provided with the Xbox 360 or can be bought separately. This device is very powerful and much better than a regular microphone. If you buy one, then **make sure it comes with the USB cable/adaptator** to plug it to your Windows computer.

If you use a Kinect you'll need to download and install [Kinect SDK and Language pack](http://www.microsoft.com/en-us/kinectforwindows/develop/developer-downloads.aspx) (search for "Latest Kinect for Windows SDK" in the page, and "Kinect for Windows Language Packs" in the "Language Packs" section -- make sure you use the correct language, for example for French you need to choose "FR-fr")

Some notes regarding the Kinect installation:
* Don't use USB 3 because the microphone won't work;
* If you use several Kinects and you want to use the video, then you have to use two different USB bus, otherwise only one video will work due to a bandwidth issue (so if you only use the audio, then you can share the same USB).

### Logs

Logs are written in daily files `bin/date-*.log`. Because DropBox take 15% CPU while syncing the log path can be commented when everythings works.

    ; Log file path (default "${basedir}/${shortdate}.log")
    logfile=${basedir}/${shortdate}.log

You can debug SARAH using the `Log2Console`. To open it, right click on the house icon available close to the Windows clock.

**Log2Console**

You'll need to configure Log2Console. After opening it:

1. Click on `Receivers...` in the top toolbar of the program;
2. In the popup, click on `Add...` and choose **"UDP (ipv4 and ipv6)"**;
3. In the configuration part of the window, define the "UDP Port Number" to **9999**;
4. Leave the "Use IPv6 Addresses" with the default value;
5. Click OK.

Now you can ask something to SARAH and see some debug data into the Log2Console window.

If it doesn't work you can try two things:

1. Go to your installation folder of SARAH and find the `log2console` folder: then open the `log2console.exe` file with the administrator rights. To do so, just right click the file and choose "Run as Administrator";
2. Or you can also try to change the "Use IPv6 Addresses" to **true** or **false** in the Receivers configuration (step #4).

<a name="upgrade"></a>
## Upgrade

If you want to udpate SARAH to a newer version you need to follow the below steps:

1. Backup (rename) current install
2. Download and unzip the new version
3. Copy the below files/folders from your previous install to the new one:
  + `custom.prop`: it's the server configuration
  + `custom.ini`: it's the client configuration (make sure that nothing has been added in the new `custom.ini`)
  + `plugins/*`: it's all your plugins
  + `profile\profile.json`: contains data about current speakers
  + `profile\faces`: contains recorded faces

### Warning

Newer version of SARAH can change structure of config files. Check documentation and release notes.

<a name="troubleshooting"></a>
# Troubleshooting

* **Rule n°1**: Don't assume it, Prove it
* **Rule n°2**: When in doubt, Reboot
* **Rule n°3**: It's OpenSource so read the code

Feel free to [fill your configuration in this googledocs](https://docs.google.com/spreadsheet/ccc?key=0AgVlv6xP-D74dFZPVHRtd2dnT0QtTHZ3S1dRbXN4TkE&usp=sharing#gid=0
) and check others issues:

## Check Install

* Try on clean install 
* Without plugins

## Check Logs

* Client: _bin/{date}.log_
    * It should say "Using Kinect Sensor" for Kinect
* Server: _script/wsrnode.log_ 

## Check Language

* SARAH is setup for CultureInfo fr-FR and require 
    * a French Operating System 
    * with Kinect language Pack
* For other languages:
    * Update custom.ini
    * Update XML Grammar

## Check Windows

* Check available record device
* Uninstall / Reinstall Kinect drivers (for issues with 2 Kinect)
* Set your record device as **default** input device
* The native windows speech recognition toolbar must not be started

## Check Hardware

Some Hardware/Software sound card driver switch to exlusive mode and messed up with SARAH (Can occure after a first sound played by XBMC).

* Uninstall Logitech Webcam driver that can conflict
* Issues with ASUS D2X windows 8 drivers
* Issues with EEEBbox B202.﻿

Sometimes there is hardware conflict between USB ! Try multiple connector.

## Check Kinect SDK

Try to run demo and samples provided by Kinect Developer Toolkit

* Check Windows Driver
* Check the green dot AND the power cable

## Check Process

Press CTRL+SHIFT+ESC to see running process to kill.

Here is a list of port used by SARAH:

| Port          | Description   | Configuration |
| ------------- | ------------- | -----         |
| 8080          | NodeJS Server | custom.ini, custom.prop |
| 8888          | C# Client     | custom.ini, custom.prop |
| 7887          | RTPServer     | custom.ini    |
| 7777          | Websocket     | custom.ini    |
| 9999          | Log2Console   |               |

## Check Spelling

* Do not scream
* Do not wait: "SARAH ...... what time is it"
* Kinect v1 is bad with hi voices (children, women, ...)

## Check Voices

* Some voices like KobaSpeech crash SARAH on first TTS.


## Ask the Community

Go to [Google+ commmunity ](https://plus.google.com/u/0/communities/105964514508504667709) to ask for help. Remember to specify:

* That you read this page
* The Operating System: Windows 7 or Windows 8
* The version: 32bit or 64bit, French, ...
* The device: Kinect or Microphone (not the same API)
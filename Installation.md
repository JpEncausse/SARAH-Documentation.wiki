Here is a [video tutorial](http://www.youtube.com/watch?v=WHvw1ONyudQ) about getting started SARAH.

## Basic Install

1. Install [.Net 4.5 Framework](http://www.microsoft.com/fr-fr/download/details.aspx?id=30653)

2. Download and Unzip [SARAH](http://encausse.net/s-a-r-a-h/)   
  ➔ When you'll unzip the SARAH package, you have to make sure to not have any space in the path. For example you can unzip to `C:\SARAH\` but not to `C:\Path with space\SARAH\`

3. (optional) [Install a TTS Voice](http://encausse.wordpress.com/2013/05/23/sarah-joshua-jarvis-yuri-et-les-autres/) or use Windows 8 voice       
  ➔ For French users, the [Virginie voice](http://www.ac-limoges.fr/ia87/spip.php?article315) is very good.

4. (optional) Edit the `config.ini` file to define your own settings

5. Run the server: double-click the file called `WSRNodeJS` or, from v3.0, the file called `Server_NodeJS`    
  ➔ a MS-DOS window will open and you can open [http://127.0.0.1:8080](http://127.0.0.1:8080) into your Web browser to check the web interface

6. Run the client - several options:    
  + if you have a microphone (not a Kinect) then double-click the `WSRMicro` file or, from v3.0, the file called `Client_Microphone`;
  + if you have a Kinect (see below the Kinect section) but you only want to use the audio (not the video) then double-click the `WSRKinect` file, or, from v3.0, the file called `Client_Kinect_Audio`;
  + if you have a Kinect (see below the Kinect section) and you want to use both audio and video then double-click the `WSRKinect` file, or, from v3.0, the file called `Client_Kinect`.

When the client is loaded you'll see a small house icon close to the clock.

### Kinect

The Kinect is provided with the Xbox 360 or can be bought separately. This device is very powerful and much better than a regular microphone. If you buy one, then make sure it comes with the USB cable/adaptator to plug it to your Windows computer.

If you use a Kinect you'll need to download and install [Kinect SDK and Language pack](http://www.microsoft.com/en-us/kinectforwindows/develop/developer-downloads.aspx) (search for "Latest Kinect for Windows SDK" in the page, and "Kinect for Windows Language Packs" in the "Language Packs" section)

### Log2Console

You can debug SARAH using the `Log2Console`. To open it, right click on the house icon available close to the Windows clock.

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

# Update

If you want to udpate SARAH to an earlier version you need to follow the below steps:

1. Keep a copy of the below files and folders that are under your installation directory of SARAH:
  + `custom.prop`
  + `custom.ini`
  + `plugins/` (the full folder)
2. Download the new version of SARAH and unzip it
3. Copy/paste the save file `custom.prop` and `plugins/` to your new installation
4. Open the new `custom.ini` file and configure SARAH (you may want to check your previous `custom.ini` to see how you configured it previously)

# Troubleshooting

* **Rule n°1**: Don't assume it, Prove it
* **Rule n°2**: When in doubt, Reboot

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
* The native windows speech recognition toolbar must not be started
* Uninstall Logitech Webcam driver that can conflict ???

## Check Kinect SDK

The Kinect SDK install demo and sample in start menu and program file. Try these demo to validate Kinect works. If not:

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

## Ask the Community

Go to [Google+ commmunity ](https://plus.google.com/u/0/communities/105964514508504667709) to ask for help. Remember to specify:

* That you read this page
* The Operating System: Windows 7 or Windows 8
* The version: 32bit or 64bit, French, ...
* The device: Kinect or Not ?



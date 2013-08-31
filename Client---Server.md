# Architecture

SARAH is a standalone windows zip with both Client and Server. Installation can be splitted between
* A NodeJS Server (on Windows, Linux, Mac, RaspberryPi)
* Multiple C# Clients (on Windows)

See also [Architecture](https://github.com/JpEncausse/SARAH-Documentation/wiki/Architecture)

# Files

Here is a list of files for client and server

## WSRNodeJS

* **NodeJS**: _Standalone install for windows_
* **ExpressJS**: _Standalone install  for windows_
* **PhantomJS**: _Standalone install  for windows_
* **plugins**: _plugin's server part_
* **script**: _server script and libraries_
* **webapp**: _html, js, css_
* **custom.prop**: _Serveur configuration_
* **WSRNode.cmd**: _Launch NodeJS_

## WSRKinect

* **bin**: _Exe, Dll, Logs_
* **macros**: _Core grammar files_
* **plugins**: _plugin's client part_
* **audio**: _recognize uploaded files_
* **dump**: _dump recognized wav and sml in debug mode_
* **medias**: _audio files to play_
* **Camera**: Facial recognition data
* **Log2Console**: Client log viewer (for windows)
* **custom.ini**: _Client configuration_
* **WSRKinect.cmd**: _Launch Kinect mode_
* **WSRMicro.cmd**: _Launch Microphone mode_

# Configuration

## Client

**custom.ini** require address of NodeJS server to send HTTP request

    ; NodeJS server address
    server=127.0.0.1
    
    ; NodeJS server port
    port=8080

## Server

**custom.prop** require address of Client. There is no clean way to handle multiple client at the moment.

    "http" : {
      "remote"    : "http://127.0.0.1:8888/"
    },

The Hologram EJS File must be configured to use Client WebSocket Address




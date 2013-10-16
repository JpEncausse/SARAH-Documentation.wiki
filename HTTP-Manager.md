The C# client start an HTTP Server to handle remote commands. This server should only be called by NodeJS.

## HTTP Client

All HTTP Request are processed by HTTP Manager.

* The manager ignore concurent call
* Response text is vocalized

Plugins **MUST** call callback({}) to avoid request hang until timout

### Clean URL 

Request URL http://127.0.0.1:8080 is replaced by custom.ini property. All plugin **MUST** use this address to be correctly overrided.

### Configuration

    ; NodeJS server address
    server=127.0.0.1
    
    ; NodeJS server port
    port=8080


## HTTP Server

### Configuration

The client start 2 HTTP server on port 8888
* 1st on IP Address (http://192.168.0.x)
* 2nd on Loopback (http://127.0.0.1)

**custom.ini**

    ; Local HTTP server port
    loopback=8888

### Commands

This is a list of all available HTTP Parameters. Some convenient NodeJS function perform the request. Otherwise use SARAH.remote().

See also: [SARAH Singleton](https://github.com/JpEncausse/SARAH-Documentation/wiki/SARAH-Singleton)

| NodeJS           | Request          | Description    |
| ---------------- | ---------------- | -------------- |
| SARAH.speak()	   | tts=...&sync=... | Trigger Text to Speech (can be sync or async) |
| SARAH.shutUp()   | notts=...        | Stop speaking    |
| SARAH.play()	   | play=...         | File.mp3 to play |
| SARAH.pause()	   | pause=...        | File.mp3 to stop |
| SARAH.keyText()  | keyText=...      | Text to type |
|                  | keyUp=...        | Key to press |
|                  | keyDown=...      | Key to press |
|                  | keyPress=...     | Key to press |
|                  | keyMod=...       | Key modifier |
|                  | status=...       | speaking if speaking |
| SARAH.runApp()   | run=...&runp=... | Application path to run and parameters |
| SARAH.activate() | activate=...     | Application to put foreground |
|                  | recognize=...    | Perform speech recognition on given audio path or upload |
|                  | listen=...       | Start / Stop listening |
|                  | context=...      | Activate context grammar |
| SARAH.face()	   | face=...         | start/stop face recognition |
| SARAH.gesture()  | gesture=...      | start/stop gesture recognition |
|                  | picture=...      | Take a picture, store it and return in response (only main Sensor)|
|                  | height=...       | Return user height [based on it's foream](https://dl.dropboxusercontent.com/u/255810/Encausse.net/Sarah/skeleton.jpg) (value tts to speech) |
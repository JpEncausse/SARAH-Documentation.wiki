### Plugins Functions

List of availablee function to control plugins life cycle.

| NodeJS           | Description     |
| ---------------- | --------------- |
| SARAH.run()	   | Run script with given data |
| SARAH.call()	   | Like run without rule dispatch |
| SARAH.last()	   | Run latest script again (v2.8) |
| SARAH.exists()   | Check if module/phantom exists (v2.8) |
| SARAH.remote()   | Run client remote commande (play, pause, …) |


To run a plugin like an HTTP request:

    // Run eedomus plugin with some parameters
    SARAH.run('eedomus', { 'periphId' : id , 'periphValue' : value });
    
    // Call eedomus plugin without forwarding result to Rule Engine
    SARAH.call('eedomus', { 'periphId' : LUMENS}, function(options){ /* do next stuff */  });

### HTTP Functions

List of available function sending an HTTP Request to Client. Request are sent using `SARAH.remote()`

See also: [Client HTTP Server](https://github.com/JpEncausse/SARAH-Documentation/wiki/HTTP-Manager#commands)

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
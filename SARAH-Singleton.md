TODO

See also: [Client HTTP Server](https://github.com/JpEncausse/SARAH-Documentation/wiki/HTTP-Manager#commands)


### JavaScript API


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


| NodeJS           | Description     |
| ---------------- | --------------- |
| SARAH.run()	 | Run script with given data |
| SARAH.call()	 | Like run without rule dispatch |
| SARAH.last()	 | Run latest script again (v2.8) |
| SARAH.exists() | Check if module/phantom exists (v2.8) |
| SARAH.remote()   |                  | Run client remote commande (play, pause, …) |
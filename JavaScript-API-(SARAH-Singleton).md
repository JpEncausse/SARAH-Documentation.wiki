# Plugins Functions

List of available functions to control plugins life cycle.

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

# HTTP Functions

List of available function sending an HTTP Request to Client. Request are sent using `SARAH.remote()`

See also: [Client HTTP Server](https://github.com/JpEncausse/SARAH-Documentation/wiki/HTTP-Manager#commands)

| NodeJS           | Request          | Description    |
| ---------------- | ---------------- | -------------- |
| [SARAH.speak()](#SARAH_speak)	   | tts=...&sync=... | Trigger Text to Speech (can be sync or async) |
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

<a name="SARAH_speak"></a>
## SARAH.speak(sentence, [callback])

### Parameters

* {String} Sentence : this is the sentence that SARAH will say 
* {Function} [callback] : (optional) this is a callback function that will be called when the sentence has been said

### Comments

The call is asynchronous (_Note: it can also be synchronous but I don't know how_). So if you do:

    SARAH.speak("Hello");
    SARAH.speak("world");
    SARAH.speak("I'm Sarah");

Then it will send 3 HTTP requests and only 1 will be said by SARAH. It's because the TTS requests are ignored when SARAH is currently speaking.

From SARAH V3.0 it's possible to change this behavior with cascading calls:

    SARAH.speak("Hello", function(){
      SARAH.speak("world", function(){
        SARAH.speak("I'm Sarah", function(){
            // ...
        })
      })
    })

It's still possible to use `SARAH.shutUp()` at any time to stop SARAH for speaking.
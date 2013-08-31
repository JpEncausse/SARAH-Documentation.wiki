The C# client start an HTTP Server to handle remote commands. This server should only be called by NodeJS.

## Configuration

The client start 2 HTTP server on port 8888
* 1st on IP Address (http://192.168.0.x)
* 2nd on Loopback (127.0.0.1)

### custom.ini

    ; Local HTTP server port
    loopback=8888

## Commands

| NodeJS           | Request         | Description   |
| ---------------- | --------------- | --------------|
| SARAH.speak()	   | tts=... | Trigger Text to Speech (can be sync or async) |
| SARAH.shutUp()   | | Stop speaking |
| SARAH.play()	   | | File.mp3 to play |
| SARAH.pause()	   | | File.mp3 to stop |
| SARAH.face()	   | | start/stop/train face recognition |
| SARAH.gesture()  | | start/stop gesture recognition |
| SARAH.keyText()  | | Text to type |
| SARAH.runApp()   | | Application path to run and parameters |
| SARAH.activate() | | Application to put foreground |
| SARAH.remote()   | | Run client remote commande (play, pause, …) |

| NodeJS           | Description     |
| ---------------- | --------------- |
| SARAH.run()	 | Run script with given data |
| SARAH.call()	 | Like run without rule dispatch |
| SARAH.last()	 | Run latest script again (v2.8) |
| SARAH.exists() | Check if module/phantom exists (v2.8) |

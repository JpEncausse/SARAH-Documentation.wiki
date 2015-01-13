# The official documentation has been moved to [http://wiki.sarah.encausse.net/](http://wiki.sarah.encausse.net/)

.   
.   
.   
.   
.   
.   
.   
.   

SARAH relies on Windows Voice Synthetiser. Here is [an article](http://encausse.wordpress.com/2013/05/23/sarah-joshua-jarvis-yuri-et-les-autres/) testing Voices with SARAH.

## Installation

Window 8 provides a quality french female Voices.

To install other voices:
* Run Windows 32bit SAPI: %windir%\SysWOW64\speech\SpeechUX\sapi.cpl
* Select your voice

For JARVIS voices buy/find _Sebastien_ from Nuance.

**Disclaimer**: _[Nuance](http://www.nuance.fr/) is a Software editor selling voices. I contact them to add OEM mâle and female voices in SARAH. I don't know the price, and hope they could do good price for free, innovative projects. I still have no answers._


## Troubleshouting

### Compatibility

* KobaSpeech crash SARAH
* Loquendo is very expensive and very complicated to install

### Override voices

* Default voice can be overrided in _custom.ini_. 
* The first TTS list all availables voices in logs.
* To trigger a first TTS call http://127.0.0.1:8888/?tts=hello

**custom.ini**

    ; The dedicated voice to use (Call http://127.0.0.1:8888/?tts=test) to list voices
    ; voice=You Voice Here

### Distortion

Sometimes the voice is scrambled. I assume it is caused by CPU usage...
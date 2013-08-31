WSRSpeechManager instanciate multiple WSRSpeechEngine to wrap a Microsoft SpeechRecognitionEngine. It relies on 2 library _System.Speech.*_ and _Microsoft.Speech.*_ for Kinect.

## In a Nutshell

The SpeechEngine **load XML grammar files to match sentences according to a given confidence level**. For each match **an HTTP Request is sent to server**.

* SARAH understand only 1 lanaguage at a time.
* Audio input is provided by device, files, network, ...

## Grammar

Speech recognition 

### Contexte (Lazy)

## RTP Server

The RTP Server listen and recognize  incoming audio throught the network. Here is the ffmpeg commande line to stream audio Kinect to Kinect.

    ffmpeg  -f dshow  -i audio="Réseau de microphones (Kinect U"   -ar 16000 -acodec pcm_s16le -f rtp rtp://127.0.0.1:7887

It should works from Raspberry Pi using the right commande line.

## File Watcher

The File Watcher will monitor the /audio folder. Append files will be recognize.
* HTTP Engine can also store incomming upload in this folder
* Mail plugin can also download attachement to this folder
WSRSpeech can instance different kind of WSRSpeechEngine to recognize audio throught the nework, in mail attachement or on FileSystem.

## Grammar

## Contexte (Lazy)

## RTP Server

The RTP Server listen and recognize  incoming audio throught the network. Here is the ffmpeg commande line to stream audio Kinect to Kinect.

    ffmpeg  -f dshow  -i audio="Réseau de microphones (Kinect U"   -ar 16000 -acodec pcm_s16le -f rtp rtp://127.0.0.1:7887

It should works from Raspberry Pi using the right commande line.

## FileSystem Watcher

The File Watcher will monitor the /audio folder. Append files will be recognize.
* HTTP Engine can also store incomming upload in this folder
* Mail plugin can also download attachement to this folder
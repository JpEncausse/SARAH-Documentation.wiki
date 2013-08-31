## Motion Detection (Depth)

* **Use:** Depth Frame
* **Module:** Internal

Trigger a StandBy mode after a given amount of time. 
   * The StandBy mode relies on Depth data. 
   * When activated other Tasks are suspended.

**custom.ini**

    ; recognize motion (default is 200ms)
    motion=200
    
    ; threashold % to detect motion (default 7%)
    motionTH=7

    ; timeout starting stand-by (default 5*60*1000 = 300000 = 2 minutes)
    standby=300000

## Color Management

* **Use**: Color Frame
* **Module**: HUE

Compute most prominent color of a color frame. Send the color to server every N milliseconds. Can be use to trigger HUE Plugin.

**custom.ini**

    ; detect most prominent (default is 0ms)
    color=45
    
    ; time in millisec between 2 prominent color
    colorTH=0

## QRCode Recognition

* **Use**: Color Frame
* **Module**: HTTP
* **Library**: [ZXing.Net](https://zxingnet.codeplex.com/)

Seek for QRCode in color frame every N milliseconds. Send URI using HTTP Request or vocalize text.

**custom.ini**

    ; recognize qrcode (default is 200ms)
    qrcode=200
    
    ; time in millisec before next QRCode (default is 2000ms)
    qrcodeTH=2000

## Gesture Recognition

* **Use**: Skeleton Frame
* **Module**: HTTP

Check all gestures described in plugins/*.gesture then fire HTTP Request. The recognition is skipped if the skeleton is messed up.
   * Keep track of skeleton height
   * Keep track of head location

**custom.ini**

    ; recognize gesture (default is 45ms)
    gesture=45

    ; time in millisec before next gestures (default is 1000ms)
    gestureTH=1000

    ; distance between head and foot must be more than this size in cm to avoid bug (defaut 80cm)
    gestureFix=80

    ; Use seated gesture
    seated=false

## Facial Recognition

* Use: Skeleton Frame
* Module: HTTP
* Library: [Emgu CV](http://www.emgu.com/wiki/index.php/Main_Page)

This feature relies on 3 independant tasks.

### Detection

Use a HaarCascade algorithm to detect faces rectangle.

### Recognition

Use EigenObjectRecognizer to compare matching faces with known database.

The recognition task keep track of seen faces. An HTTP request is sent for each changes

### Trainning

Save an image of a new trained face. The image name contains user id. A user can have multiple trained faces.

### Configuration

    ; detect faces position (default is 45ms)
    facedetec=45

    ; recognize faces (default is 200ms)
    facereco=200

    ; timeout in millisec for a given face (5*60*1000)
    faceTH=300000

# Experimental

## WebSocket Server

wrap and dispath all frames to asynchronous tasks triggered every N milliseconds. The WebSocket server is only streaming the main sensor.

## WSRCamera
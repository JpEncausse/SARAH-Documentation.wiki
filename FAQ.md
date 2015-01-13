# The official documentation has been moved to [http://wiki.sarah.encausse.net/](http://wiki.sarah.encausse.net/)

.   
.   
.   
.   
.   
.   
.   
.   

The [FAQ in French is here](http://encausse.wordpress.com/s-a-r-a-h/s-a-r-a-h-foire-aux-questions/).

### How to help ?

* Talk on Social Networks, Blogs, Comments
* Show SARAH to friends
* Build new plugins

### Where is Help ?

* In this FAQ
* In [Documentation](http://encausse.wordpress.com/s-a-r-a-h/s-a-r-a-h-documentation/) (FR)
* In Plugin's documentation
* On [GitHub Wiki](https://github.com/JpEncausse/SARAH-Documentation/wiki)
* On [GooglePlus](https://plus.google.com/u/0/communities/105964514508504667709)

### What are requirement ?

* See [requirement](https://github.com/JpEncausse/SARAH-Documentation/wiki/Requirement)
* Windows 7 ou 8
* A microphone or Kinect
* Internet

### I do not have Kinect ?

* It works with simple microphone
* Gesture, Face, QRCode, ... recognition require a Kinect

### What Kinect should I use ?

* Kinect 1 for XBox360
    * Very cheap (40€ on LeBonCoin)
    * MUST have USB and Alimentation
    * According to licence: for developer only (so SARAH)
* Kinect 1 for Windows
    * Very Expensive
    * See closer things
* Kinect 2 for Windows
    * Very Expensive
    * In beta testing (may be in few month)

### Delete my speech recognition profile

It's not good to do the speech recognition too many times. So you can try deleting your "speech recognition profile" if SARAH doesn't understand you correctly anymore.  
Go to `Control Panel` ➜ `Speech Recognition` ➜ `Advanced speech options` ➜ `Recognition Profiles` ➜ `Delete...`

### How to take a picture with a Kinect ?

Here are the steps :

1. edit `custom.ini` and make sure to have `only=false`
2. close SARAH and re-open the server and the Kinect client (e.g. `Client_Kinect_(Windows).cmd`)
3. if it's working you can right-click on the SARAH client icon (the house in the systray) and choose "Kinect_0" ; that gives you access to the camera/motion/gesture/recognition
4. now you can easily take a picture calling the URL [http://127.0.0.1:8888/?picture=true] (the picture will appear in the browser and will be stored into the `/medias` folder of SARAH)

### I do not have Home Automation ?

* SARAH trigger script not dedicated to Home Automation
* Script can scrap Internet
* Script can trigger Internet of Things
* Some script are periodical (CRON)

### What SARAH means ? SIRI ?

* S.A.R.A.H. = Self Actuated Residential Automated Habitat
* From TV Show Eureka

### How to install SARAH ?

* See [Getting Started](http://encausse.wordpress.com/2013/05/02/sarah-getting-started/) (FR)
* See [Getting Started](https://github.com/JpEncausse/SARAH-Documentation/wiki/Installation) (Wiki)

### What language SARAH is speaking ?

* Works in one language (defined in custom.ini)
* 95% of plugin's grammar is in Freanch
* Do not forget to install Windows and Kinect Language Pack in the target language

### How to make a plugin ?

* Read article « [Mon premier plugin](http://encausse.wordpress.com/2013/05/02/sarah-mon-premier-module/) »
* Read [documentation]() (wiki)
* Look at the other plugins


### What are plugin's file path ?

* plugins/{name}/{plugin}.js (script ou phantomjs)
* plugins/{name}/{plugin}.prop (propriétés)
* plugins/{name}/{plugin}.xml (grammaire)
* plugins/{name}/{plugin}.gesture (gesture)
* plugins/{name}/index.html (body html du plugin)
* Anything else ...

### How to use QRCode ?

* Build and Print a QRCode from [ZXing](http://zxing.appspot.com/generator).
* Set a plugin's URL
* Show QRCode to Kinect (+/- 80cm)

### How to split SARAH on computers ?

* See [documentation](https://github.com/JpEncausse/SARAH-Documentation/wiki/Client---Server) (wiki)

### Why Windows, Kinect and C# ?

* It works very well
* It has the best ROI
* Kinect is amazing
* See also [Microsoft vs Google](http://encausse.wordpress.com/2013/05/23/sarah-google-vs-microsoft/)


### Why not SaaS ?

* Security reason (CSRF, Users, DDoS, ...)
* Local network request (no proxies)
* Local process .exe
* I18N

### What is the scope of SARAH ?

* Do things simple
* Do LEGO with existing components (no research)
* Learn & have fun

### What's next ?

* I do not want to make a Startup
* I want to change the world and do cool things
* It's also a skill check and a way to learn many things 

May be one day Microsoft, Google, Withings, ... will look at SARAH

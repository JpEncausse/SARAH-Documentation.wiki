Official plugins are available from Application Store. [Here is the list](http://dl.dropboxusercontent.com/u/255810/Encausse.net/Sarah/plugins/index.html).

## Installation

### AppStore

* Open web interface ([http://127.0.0.1:8080](http://127.0.0.1:8080))
* Go to 'Store' (top menu)
* Install the required plugins (try again and again if it fails)
* Restart NodeJS

### Manual

Unzip archive following the given structure:
* plugins/demo/demo.js
* plugins/demo/demo.prop
* plugins/demo/demo.xml

## Configuration

Installed plugins are visible in home page portal. 

![Portlet](https://dl.dropboxusercontent.com/u/255810/Encausse.net/Sarah/github/portlet.jpg)

1. Configuration
2. Documentation
3. File Editor

Some plugins provides custom portlet. Click upper right corner  to flip sides.

## Documentation

* Read the documention
* See the XML files to see the vocal commands
* Rule n°3: read the code many plugins are POC or demo

## Troubleshooting

### Plugin don't install
   
It's a known bug related to GitHub.

* Try again
* Manual install plugin downloaded in /temp/   

### NodeJS is broken

If logs contains module not found that means the demo.js is not available. This is often caused by a wrong install or a broken demo.prop

### WebSite is broken

* There is know bug with Internet Explorer. Use real browser like Chrome !
* Some touch device like LeapMotion can conflict with Portal Drag and Drop
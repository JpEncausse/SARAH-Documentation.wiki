Official plugins are available from Application Store. [Here is the list](http://dl.dropboxusercontent.com/u/255810/Encausse.net/Sarah/plugins/index.html).

* [Installation](#installation)
* [Configuration](#configuration)
* [Documentation](#documentation)
* [Troubleshooting](#troubleshooting)
* [Create a plugin](#create-a-plugin)

***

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

***

## Create a plugin

### Files structure

_To complete_

### Files content

_To complete_

### Publish the plugin

#### Option 1: GitHub

[GitHub](http://www.github.com) is free and permits to deal with the versionning, the bugs, issues, and so on.

Go to [GitHub](http://www.github.com) and create a new repository called `SARAH-Plugin-{Name}` (where `{Name}` is the name of your plugin, e.g. "XBMC").

Your repository must contain the below files/folders :
* `build/`: this folder is for the ZIP archives (see ["Content of the ZIP file"](#content-of-the-zip-file) below)
* `plugins/{Name}/`: this folder will contain the files of your plugin (see ["Files Structure"](#files-structure) above) (replace `{Name}` with your plugin name in lower case)
* `README.md` (optional): a file to describe your project
* `changelog.md` (optional): a file to explain the changes you've done on your plugin

#### Option 2: Send a ZIP file

Instead of hosting your plugin on GitHub you can simply send a ZIP file to `sarah.project [a] encausse.net` (see below).

#### Content of the ZIP file

If you host the ZIP file on GitHub, then the limit size is 10Mo.

Rules to follow to create the ZIP file:
* The plugin name must be in lower case, without any blank space (e.g. "xbmc" or "freebox" or "messagetohome")
* Try to find a name that is relevent and obvious enought
* You must directly select the files of your plugins and zip them (you must **not** select the folder, but only the files inside the folder to create the archive)
* **Github**: the ZIP file must be moved to `/build/` and named as `{Name}-release.zip` (with `{Name}` is your plugin name in lower case)

#### Publishing

For the plugin to be included into the store, you need to send an email to `sarah.project [a] encausse.net` with the below information:
* Name: {plugin name in lower case}
* Description: {one sentence to describe your plugin}
* Version: {1.0} (with 2 digits)
* Author: {main author}
* URL: {link to a G+ post or to your GitHub repository}
* File: {link to the ZIP file, or attachment}

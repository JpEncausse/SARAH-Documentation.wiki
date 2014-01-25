# Sending an HTTP Request

SARAH relies on NodeJS API, [the Tutorial "Demo 5"](http://encausse.wordpress.com/2013/05/02/sarah-mon-premier-module/) explain how to build a plugin sending a request to a 3rd party HTTP API.

```javascript
exports.action = function(data, callback, config, SARAH){
  var url = 'http://.../';
  var request = require('request');
  request({ 'uri' : url }, function (err, response, body){
    if (err || response.statusCode != 200) {
      return callback({'tts': "Action failed"});
    }
    // ... Here you should parse body ...
    // var json = JSON.parse(body);
    callback({'tts': 'The answer' });
  }
}
```

In this sample the body is parsed using NodeJS JSON libraries. But you could also pars XML or any other text processing feature.

```javascript
var xml2js = require('xml2js');
var parser = new xml2js.Parser({trim: true});
parser.parseString(body, function (err, xml) {
  var root = xml.root; // see documentation
  // Remember code is asynchronous
  // So you should call callback({ ... }) here
}); 
```

# Scraping with Cheerio or PhantomJS
# Rewriting grammar
# Scheduling actions
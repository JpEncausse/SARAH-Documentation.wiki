The C# client start an HTTP Server to handle remote commands. This server should only be called by NodeJS.

## Configuration

The client start 2 HTTP server on port 8888
* 1st on IP Address (http://192.168.0.x)
* 2nd on Loopback (127.0.0.1)

### custom.ini

    ; Local HTTP server port
    loopback=8888

## Commands


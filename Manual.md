## Installation

* download and unzip the installation package (https://github.com/zyclonite/nassh-relay/releases/download/v0.1-alpha/nassh-relay-0.1.zip)
* edit the config.xml file to your needs
* start the application with `java -jar nassh-relay.jar`

## Configuration

### webservice

_hostname_ - bind ip for the webservice listener
_webport_ - port to listen on

### application

_relay-url_ - the public available endpoint of your relay service
_max-sessions_ - maximum allowed ssh client connections
_blacklist_ - list of networks or hosts that are not allowed for ssh clients (use cidr notation for networks)

## Nginx proxy config

if you run the application behind a webserver, you need to pass a _X-Real-IP_ header to be able to log the client ip

### example configuration

        location /cookie {
                proxy_pass http://localhost:8080/cookie;
                include proxy_params;
        }

        location /proxy {
                proxy_pass http://localhost:8080/proxy;
                include proxy_params;
        }

        location /read {
                proxy_pass http://localhost:8080/read;
                include proxy_params;
        }

        location /write {
                proxy_pass http://localhost:8080/write;
                include proxy_params;
        }

        location /connect {
                proxy_pass http://localhost:8080/connect;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
                include proxy_params;
        }
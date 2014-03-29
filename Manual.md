## Requirements

* Java 1.7+ runtime
* (optional) nginx webserver

## Installation

* download and unzip the installation package (https://github.com/zyclonite/nassh-relay/releases/download/v0.5-alpha/nassh-relay-0.5.zip)
* edit the config.xml file to your needs
* start the application with `java -jar nassh-relay.jar`

## Configuration

### webservice

_hostname_ - bind ip for the webservice listener

_webport_ - port to listen on

### application

_relay-url_ - the public available endpoint of your relay service
> make sure the /cookie and /proxy endpoints share the same domain if you are using authentication

_max-sessions_ - maximum allowed ssh client connections

_tcp-session-timeout_ - timeout for the tcp tunnel to the ssh endpoint in seconds

_auth-session-timeout_ - timeout for the google authenticated session in seconds

_blacklist_ - list of networks or hosts that are not allowed for ssh clients (use cidr notation for networks)

_authentication_ - switches google plus authentication on or off

### access-list

_user_ - requires fields <id> (google plus userid) and a list of networks or hosts like in the blacklist (a host or network granted access for a user will override a blacklist entry)

### client\_secrets.json

if you want to use authentication, you need to fill in your api project account details in the client_secrets.json file
to get this details follow these steps
* goto https://code.google.com/apis/console
* create a project
* enable _Google+ API_ under APIs
* under _Credentials_ -> _Client ID for web application_ add your relay url to _Javascript Origins_
* download the json file by clicking _Download JSON_
* rename the json to client_secrets.json and move it in the root of your nassh-relay folder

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
                proxy_read_timeout 10m;
                include proxy_params;
        }
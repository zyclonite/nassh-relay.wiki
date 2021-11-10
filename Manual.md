## Pre-Requirements

* install the _Secure Shell_ [extension](https://chrome.google.com/webstore/detail/secure-shell-extension/iodihamcpbpeioajjeobimgagajmlibd) to your browser  
  or if you are using Chrome-OS install the [app](https://chrome.google.com/webstore/detail/secure-shell-app/pnhechapfaindjhompbnflcldabbghjo)
* source-links: [nassh-source](https://chromium.googlesource.com/apps/libapps/+show/master/nassh) [faq](https://chromium.googlesource.com/apps/libapps/+/master/nassh/doc/FAQ.md)
* usage: add `--proxy-host=<your relay host/ip> [--proxy-port=8022] [--use-ssl] [--use-xhr]` to your _relay options_

## Requirements

* Java 11+ runtime
* (optional) reverse proxy (nginx, caddy, traefik)

## Installation

* download and unzip the installation package [relay-1.1.12.zip](https://github.com/zyclonite/nassh-relay/releases/download/1.1.12/nassh-relay-1.1.12.zip)
* edit the config.json file to your needs
* start the application with `./run.sh`
* or via docker with `docker run -d --name nassh-relay -p 8022:8022 -v /<path>/config.json:/opt/config.json zyclonite/nassh-relay`

## Configuration

### webservice

_host_ - bind ip for the webservice listener (default: 0.0.0.0)

_hostname_ - deprecated alias of _host_

_port_ - port to listen on (default: 8022)

_ssl_ - enable ssl (default: false)

_pemKeyCertOptions.keyPath_ - private key (RSA or EC - PKCS12 encoded)

_pemKeyCertOptions.cerPath_ - certificate (X509 endoded)

### application

_max-sessions_ - maximum allowed ssh client connections

_tcp-session-timeout_ - timeout for the tcp tunnel to the ssh endpoint in seconds

_auth-session-timeout_ - timeout for the google authenticated session in seconds

_authentication_ - switches google authentication on or off (_ssl_ recommended)

_secure-cookie_ - secure cookies when authentication is turned on (default: true, turn it off if _ssl_ is `false`)

### blacklist

_items_ - list of networks or hosts that are not allowed for ssh clients (use cidr notation for networks)

### accesslist

_items_ - requires fields <id> (google plus userid), <email> or <domain> and a list of networks or hosts similar to the blacklist (a host or network granted access for a user will override a blacklist entry)

### google-sso

if you want to use authentication, you need to fill in client-id and client-secret from your api project (google cloud),
to get this details follow these steps
* goto [api console](https://console.cloud.google.com/apis/credentials)
* create a project
* create _Credentials_ -> _OAuth client ID_ and add your relay url to _Authorized JavaScript origins_
* copy/paste _Client ID_ and _Client Secret_ to your config.json
* do not forget to switch _authentication_ on

## Nginx proxy config

if you run the application behind a webserver, you need to pass a _X-Real-IP_ header to be able to log the client ip

### example configuration

    server {
        listen 80;
        listen [::]:80;

        server_name relay.wsn.at;

        location /cookie {
                proxy_pass http://localhost:8022/cookie;
                proxy_set_header Host $server_name:$server_port;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_max_temp_file_size 0;
                proxy_buffering off;
        }

        location /proxy {
                proxy_pass http://localhost:8022/proxy;
                proxy_set_header Host $server_name:$server_port;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_max_temp_file_size 0;
                proxy_buffering off;
        }

        location /read {
                proxy_pass http://localhost:8022/read;
                proxy_set_header Host $server_name:$server_port;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_max_temp_file_size 0;
                proxy_buffering off;
        }

        location /write {
                proxy_pass http://localhost:8022/write;
                proxy_set_header Host $server_name:$server_port;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_max_temp_file_size 0;
                proxy_buffering off;
        }

        location /connect {
                proxy_pass http://localhost:8022/connect;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $server_name:$server_port;
                proxy_set_header Connection "upgrade";
                proxy_read_timeout 10m;
                proxy_set_header Host $http_host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_max_temp_file_size 0;
                proxy_buffering off;
        }
    }
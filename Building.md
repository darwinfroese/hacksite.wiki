# Building Hacksite

Currently building hacksite is hands-on and requires `sudo` privileges and a unix system. The `sudo` privileges are so that the same build process can be used locally and when deployed in AWS.

## Requirements

* yarn (latest version)
* vue.js (version 2)
* golang (latest)

## Building

1. Run `make` or `make web` and `make server` (the single `make` call will do both)
2. Create a folder `/var/www/hacksite` that the web files will be served from
3. Copy the webdist folder to `/var/www/hacksite`
4. Run hacksite with sudo privileges since it binds to port `*:80`

If you want to run it on another system, you will have to change the values of the web files in [this file](https://github.com/darwinfroese/hacksite/blob/master/server/cmd/server.go#L27).

## Running the webclient in dev mode
If you want to run the webclient in dev mode, you will have to update [this url](https://github.com/darwinfroese/hacksite/blob/49c8afb2f83f22ef4bfe6f283c7ac8a1355ae1a7/webclient/src/database.js#L9) to point to your running web server.
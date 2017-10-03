# Building Hacksite

Currently building hacksite is hands-on and requires `sudo` privileges and a unix system. The `sudo` privileges are so that the same build process can be used locally and when deployed in AWS.

## Requirements

* yarn (latest version)
* vue.js (version 2)
* golang (latest)

## Building

### Preparing server

Install go resources
``` 
    go get github.com/darwinfroese/hacksite/server/pkg/api
    go get github.com/darwinfroese/hacksite/server/pkg/database
    go get github.com/darwinfroese/hacksite/server/pkg/scheduler 
```

### Preparing front end

Install node dependencies
`yarn` or `npm install`

## Building Locally

If you want to build and run hacksite locally you will want to run the following commands

```
make local # this will generate the certificates, build the web client, and build the server
./Hacksite # this will launch the server using the values in the environment file
```

If you want to launch a production version of Hacksite, check out this page [here](production_build).
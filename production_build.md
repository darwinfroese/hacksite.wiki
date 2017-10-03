# Hacksite Production Build

The following documentation will help you get hacksite running in "production mode". For me, this means running on an EC2 instance in AWS.

### Setup

1. SSL

The first thing you are going to want to do is get some certificates for SSL, I am using certificates verified by [Lets Encrypt](https://letsencrypt.org) and were generated using their `certbot` tool.

2. Production Environment

Next, you are going to want to create an environment file with your production environment settings. For example:

```json
{
    "Port": ":443", // the standard HTTPS port
    "KeyLocation": "/location/to/key/file",
    "CertLocation": "/location/to/cert/file",
    "WebFileLocation": "/location/to/web/files"
}
```

### Building

To build the server for production, you are going to want to run the `makefile` with an environment variable that specifies where your environment file is on your production server.

```bash
make PROD_ENVIRONMENT_FILE=/path/to/env/file/on/production/server
```

### Deploying

Now you will need to copy over the following files:

1. the `webdist/` folder contents
2. the `hacksite` binary
3. the `prod.env.json` (or similar) environment file you created

On your production machine, you will then have to move your files to the correct locations and run the hacksite application (as a super user).
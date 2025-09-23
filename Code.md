# The Code
The source code is made to be instructional, do not use in production environments. The code is written with readability in mind, not performance.

# Prepare to use / installation 

## Online
The code has been deployed, ready to use, in the cloud (Docker instance) on https://api.delathouwer.me/foss4gbe/v1

## Docker
The code can be deployed in a local Docker, see `docker-hub-build.sh`

## Local
Either start the code from VS Code (or alt) or from a prompt.
Make sure [nodejs](https://nodejs.org/en) is installed (> v20), then `npm update`

# Usage
After startup, the service indicates the endpoints:

```
BasePath for data is  /Users/<username>/Documents/GitHub/ogc-api-kennissessie/data
Found 6 datasets
Found 4 processes
Found 2 metadata records

index.js:41
OGC API Feature & Processes listening on:
  Host: 0.0.0.0
  Port: 8080
  Service Root: /foss4gbe/v1

Accessible URLs:
  http://192.168.0.174:8080/foss4gbe/v1
  http://localhost:8080/foss4gbe/v1
  http://127.0.0.1:8080/foss4gbe/v1
```

## HTML
Head to one of the address above in your favorite browser.

## Bruno
The repo has a bruno directory with all calls. Make sure you set the `environment`!

## QGIS
Use the endpoint in the new API Features connection in QGIS.
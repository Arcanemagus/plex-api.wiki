Plex's Photo transcoder is used throughout the service to serve images at specified sizes.

Endpoint:
/photo/:/transcode

Known Request Params:
* width
* height
* opacity - 0-100
* background - hex color
* format - png, jpg
* blur - 0-100
* minSize - unknown, always '1' in web interface requests
* upscale - also always 1
* url - path to image within Plex
* X-Plex-Token

Example Request from Plex Media Server.log:

`/photo/:/transcode?width=110&height=165&minSize=1&url=%2Flibrary%2Fmetadata%2F398%2Fthumb%2F1494993051%3FX-Plex-Token%3Dxxxxxxxxxxxxxxxxxxxx`
# Playback

## Play Specified Media

```
http://<CLIENT IP>:<CLIENT PORT>/player/playback/playMedia?key=%2Flibrary%2Fmetadata%2F<MEDIA ID>&offset=0&X-Plex-Client-Identifier=<CLIENT ID>&machineIdentifier=<SERVER ID>&address=<SERVER IP>&port=<SERVER PORT>&protocol=http&path=http%3A%2F%2F<SERVER IP>%3A<SERVER PORT>%2Flibrary%2Fmetadata%2F<MEDIA ID>
```

  * /player/playback/setStreams?audioStreamID=X&subtitleStreamID=Y&videoStreamID=Z
  * /player/playback/skipTo?key=X - Playback skips to item with matching key.
  * /player/playback/playMedia - now accepts key offset machineIdentifier


## Player Control
Example complete HTTP request  
```
http://<CLIENT IP>:<CLIENT PORT>/player/playback/play?type=music&commandID=0&X-Plex-Token=<PLEX TOKEN>&X-Plex-Target-Client-Identifier=<CLIENT ID>
```

# API Endpoints
  * /player/navigation/home
  * /player/navigation/music
  * /player/navigation/moveUp
  * /player/navigation/moveDown
  * /player/navigation/moveLeft
  * /player/navigation/moveRight
  * /player/navigation/select
  * /player/navigation/back
  * /player/playback/play
  * /player/playback/pause
  * /player/playback/stop
  * /player/playback/skipNext
  * /player/playback/skipPrevious
  * /player/playback/stepForward
  * /player/playback/stepBack
  * /player/playback/setParameters?volume=100?&shuffle=0/1&repeat=0/1/2
  * /player/playback/seekTo?offset=XXX - Offset is measured in milliseconds.
  * /player/navigation/nextLetter
  * /player/navigation/previousLetter
  * /player/navigation/toggleOSD

# Query Parameters
  * type:music/photo/video (required)
  * commandID:0 (required)
  * X-Plex-Token:<PLEX TOKEN> (optional)
  * X-Plex-Target-Client-Identifier:<CLIENT ID> (required)
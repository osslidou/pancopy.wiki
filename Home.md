The node.js does the following:
- starts a new instance of google chrome with a custom chrome extension
- automatically navigates to pandora.com and logs you in
- initiates a websocket connection between the chrome extension and the nodeJs app
- when the user hits thumbUp, the song is automatically downloaded to a local folder
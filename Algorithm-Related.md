# Endpoint

### POST: /groups/build/playlist
Endpoint used to generate a playlist. Collects the user data from everyone in the group. Pass all the user ids that should be used for the playlist.
RefreshToken is not needed right now
```
Request Body: 
{ 
  groupCode: String, 
  userID: [String], 
  refreshToken: String,
  playlistName: String
}
```

### POST: /groups/AddToSpotify
Endpoint used to add a previously generated playlist to the users Spotify. Request body below. Someone correct me if I'm using the right request too.
Note that the playlistID is the corresponding objectID in mongoDB. the prop name in mongoDB is "_id". It responds with message successful and the corresponding spotifyPlaylistID which can be used to find the playlist doing:
"https://open.spotify.com/playlist/<playlistID>"
```
{
   playlistID: String,
   refreshToken: String,
   groupCode: String
}
```


### GET: Get playlist for displaying

// Create playlist Post generate playlist 
// Add plyalist to Spotify 
// get group playlist

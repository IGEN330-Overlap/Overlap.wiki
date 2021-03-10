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

### POST: Save playlist to spotify


### GET: Get playlist for displaying

// Create plalist Post generate playlist 
// Add plyalist to Spotify 
// get group playlist

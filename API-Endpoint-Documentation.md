# API Endpoint Documentation:
### POST: /users/login
Use case:
After successful authentication using our landing page, make request to backend to create user object in database. The API will check if the user already exists in the database, and only add a user object entry in the case where there is no user. Request body requires the refresh token taken from the SpotifyAPI after user authentication. 

Expected request JSON:
```
{refreshToken: string}
```

Returns:
```
{
  userID: String (Users unique SpotifyID),
  refreshToken: String (Users refresh token),
  name: String (Users display name from Spotify),
  imageURL: (URL of the users image profile,
  email: data.body.email,
  musicalProfile: [Number] Array characterizing the avg of each musical attribute,
  topTracks: [Tracks] Array with all the top tracks and their features,
  topArtists: [Artists] Array with all the top artists and the relevant info,
}
```

### POST: /groups/create
Use case:
Consume endpoint for group creation, and use groupCode return to redirect to group page.

Expected request JSON:
```
{
name: Name of the group to be created. (string)
spotifyID: ID of the user creating the group who will be tagged as the group leader. (string)
}
```

Returns:
```
groupCode: Unique code for the group. (string)
```

### POST: /groups/join
Use case:
Consume endpoint for group joining, and use groupCode return to redirect to group page. If group does not exist yet, API will respond with error.

Expected request JSON:
```
{    
    groupCode: Code of the group user is attempting to join. (string)
    spotifyID: ID of the user joining the group. (string)
}
```

Returns:
```
{status: 200 (Okay) or 404 (Not found) (status)}
```

### POST: /groups/leave
Use case:
Consume endpoint for group leaving, and use groupCode return to redirect to group page. If group does not exist yet, API will respond with error.

Expected request body:
```
{
    groupCode: Code of the group the user is attempting to leave. (string)
    spotifyID: ID of the user leaving the group. (string)
}
```

Returns:
```
{status: 200 (Okay) or 404 (Not found) (status)}
```

### GET: /groups/:groupCode/users
Use case:
Make request with a groupCode, and the API will respond with an array of user objects which belong to the group. To use, replace ":groupCode" with the group code.

Request parameter:
```
groupCode: String (code of the group in question)
```
Return:

```
Array of user objects. ([array])
```

### GET: /users/:userID/groups
Use case:
Request with userID parameter and API will return with an array of group objects which the user belong to. To use, replace ":userID" with the user ID of the user you want to find groups from. 

Request body:
```
userID: String (userID of the user in question)
```

Return:
```
Array of group objects. ([array])
```

### POST: /groups/deletePlaylist
Use to delete a playlist from the group on our DB
Expected request body:
```
{
   groupCode: String,
   playlistID: String
}
```

### POST: /groups/changeGroupName
Used to change a groups name
Expected request body:
```
{
   newGroupName: String,
   groupCode: String
}
```
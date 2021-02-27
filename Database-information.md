TO ADD: PLAYLIST MODEL/STRUCTURE
# MONGO DB
We used MongoDB to store our data. If you have trouble accessing, finding or traversing, the DB then message Brendan or Kevin for help. This can be used to help in testing and other things to verify endpoints work.

# Data formatting

### MongoDB "User"
Our DB model characterizes the relevant information from a user. to get more information on the model it is just easiest to link to the source model which can be found [here](https://github.com/IGEN330-Overlap/Overlap/blob/master/backend/Models/user.model.js)

### MongoDB "Group"
Our DB model defining our groups. These are the groups that users join and are able to generate playlists within. To get the complete information on the model you can find the source code [here](https://github.com/IGEN330-Overlap/Overlap/blob/master/backend/Models/group.model.js)

### Spotify "Tracks"
For information on the specific meanings for certain song attributes it can be found [here](https://developer.spotify.com/documentation/web-api/reference/#object-audiofeaturesobject)

This data is typically used for the algorithm and user insights and comparison tools. Note this is not a DB model but embedded in the User model
```
{
   trackName: String
   trackID: String
   trackPopularity: Number
   linkURL: String
   imageURL: String
   artistName: String
   danceability: Number
   energy: Number
   key: Number
   loudness: Number
   mode: Number
   speechiness: Number
   instrumentalness: Number
   valence: Number
   duration_ms: Number
}
```
### Spotify "Artists"
This data can be used for the user comparison tool primarily. Influence on the algorithm is tbd. Note this is not a DB model but embedded in the User mode
```
{
   artistName: String
   artistID: String
   followerCount: Number
   artistPopularity: Number
   imageURL: String
   linkURL: String
}
```
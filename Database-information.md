# Data formatting

### Spotify "Tracks"
For information on the specific meanings for certain song attributes it can be found [here](https://developer.spotify.com/documentation/web-api/reference/#object-audiofeaturesobject)

This data is typically used for the algorithm and user insights and comparison tools.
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
This data can be used for the user comparison tool primarily. Influence on the algorithm is tbd.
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
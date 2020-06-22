path to Back API: POST baseUrl/api/v1/track_playlists

body structure:
```
{
  added_by_id: id,
  track_spotify_id: "track_spotify_id",
  playlist_id: playlist_id,
  
}
```

response structure 
```
{
  "id": 1,
  "track_spotify_id": "2PR4jVXzyjCky2PkONvipq",
  "playlist_id": 68,
  "is_played": false,
  "is_playing": false,
  "created_at": "2020-06-22T09:08:14.371Z",
  "updated_at": "2020-06-22T09:08:14.371Z",
  "status": "success",
  "added_by": {
    "id": 27,
    "username": "High Level Assembly"
  },
  "score": 5,
  "has_voted_up": true,
  "has_voted_down": false
}
```
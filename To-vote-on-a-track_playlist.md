path to Back API: 

POST baseUrl/api/v1/track_playlists/id/up_vote AND
POST baseUrl/api/v1/track_playlists/id/down_vote

request body 
```
{
   voted_by_id: id
}
```

success response structure: see [this page](https://github.com/MixUpTeam/MixUpFront/wiki/To-add-a-track-to-an-existing-playlist)
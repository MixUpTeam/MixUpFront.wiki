path "POST /api/v1/track_playlist/id/up_vote" 

path "POST /api/v1/track_playlist/id/down_vote" 

body
```
{  
  track_playlist: {
    voted_by_id: current_user_id
  }
}
```

response: see [this page](https://github.com/MixUpTeam/MixUpFront/wiki/To-add-a-track-to-an-existing-playlist)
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
   status: "ok",
   id: id,
   track_spotify_id: track_spotify_id_of_this_instance,
   playlist_id: playlist_id,
   created_at: created_at,
   updated_at: updated_at,
   up_votes: total_of_up_votes,
   down_votes: total_of_down_votes,
   user_already_voted_on_entry: a_boolean,
   added_by: {
     id: added_by_id,
     username: username_of_added_by
   }
}
```
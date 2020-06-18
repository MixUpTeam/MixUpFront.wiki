path to Back API: POST baseUrl/api/v1/playlists

body structure:
```
{
  owner_id: id,
  name: "name"
}
```

response structure 
```
{
   status: "ok",
   id: id_of_the_playlist,
   name: name_of_the_playlist,
   owner: {
     id: id_of_owner,
     username: username_of_owner
   },
   entries: [
     { id: track_playlist_id_of_first_instance,
       track_spotify_id: track_spotify_id_of_first_instance,
       up_votes: total_of_up_votes,
       down_votes: total_of_down_votes,
       user_already_voted_on_entry: a_boolean
     },
     { id: track_playlist_id_of_second_instance,
       track_spotify_id: track_spotify_id_of_second_instance,
       up_votes: total_of_up_votes,
       down_votes: total_of_down_votes,
       user_already_voted_on_entry: a_boolean
     },
     ...
   ]
}
```
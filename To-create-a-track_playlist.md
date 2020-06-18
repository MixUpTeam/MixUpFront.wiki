path to Back API: POST baseUrl/api/v1/track_playlists

body structure:

`{`
   `"added_by_id": "integer",`
   `"track_spotify_id": "string",`
   `"playlist_id": "integer"`
`}`

response structure

`{`
  `status: "ok",`
  `"id": "integer",`
  `"added_by_id":  {`
     `"id": id_of_owner,`
     `"username": username_of_owner`
   `},`
  `"track_spotify_id": "string",`
  `"playlist_id": "integer",`
  `"is_played": false,`
  `"is_playing": false,`
  `"created_at": "date",`
  `"updated_at": "date"`
`}`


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
     {
       first_instance
     },
     {
       second_instance
     },
     ...
   ]
}
```
For response structure on each instance, see [this page](https://github.com/MixUpTeam/MixUpFront/wiki/To-add-a-track-to-an-existing-playlist) (each instance doesn't have to return a `status`)
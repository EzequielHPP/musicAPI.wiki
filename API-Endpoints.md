## Music api Endpoints

Also for every request made to the API you need to have the token that was give to you when you registered on the request header like:
```
Authorization: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

| Methood | Endpoint                        | Description                        | Returns                                   |
|---------|---------------------------------|------------------------------------|-------------------------------------------|
| GET     | /api/v1/albums                  | Get all albums                     | Array of Albums objects                   |
| POST    | /api/v1/albums                  | Create a new Album                 | Album object                              |
| GET     | /api/v1/albums/{album}          | Get a Album                        | Album object, with Artist info and Genres |
| PATCH   | /api/v1/albums/{album}          | Update an Album                    | Album object, with Artist info and Genres |
| DELETE  | /api/v1/albums/{album}          | Delete an Album                    | Confirmation array                        |
| GET     | /api/v1/albums/{album}/tracks   | Get all tracks for a certain album | Album object, with array of Track objects |
| GET     | /api/v1/artists                 | Get all Artists                    | Array of Artist objects                   |
| POST    | /api/v1/artists                 | Create a new Artist                | Artist object                             |
| GET     | /api/v1/artists/{artist}        | Get a Artist                       | Artist object                             |
| PATCH   | /api/v1/artists/{artist}        | Update Artist                      | Artist object                             |
| DELETE  | /api/v1/artists/{artist}        | Delete an Artist                   | Confirmation array                        |
| GET     | /api/v1/artists/{artist}/albums | Get all albums by an Artist        | Artist object with array of albums        |
| GET     | /api/v1/artists/{artist}/tracks | Get all tracks by an Artist        | Artist object with array of tracks        |
| GET     | /api/v1/tracks                  | Get all tracks                     | Array of Tracks objects                   |
| POST    | /api/v1/tracks                  | Create a new Track                 | Track object                              |
| GET     | /api/v1/tracks/{track}          | Get a Track                        | Track object                              |
| PATCH   | /api/v1/tracks/{track}          | Update Track                       | Track object                              |
| DELETE  | /api/v1/tracks/{track}          | Delete a track                     | Confirmation array                        |

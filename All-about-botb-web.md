## Production
- http://botb.slowbirds.org  
- deployed to Heroku https://botbportal.herokuapp.com/  
- auto deployment from production branch  

## Staging
- http://botb-stage.slowbirds.org
- deployed to Heroku http://botbportal-staging.herokuapp.com/
- auto deployment from master branch

## Database

not yet

## API

### Response

always result from JSON

#### HTTP STATUS

| **STATUS** |     **Mean**    |
| ---------- | --------------- |
|     200    |        OK       |
|     404    |     no data     |
|     500    |   system error  |
|     503    | parameter error |


### parameters

| name   | type       | sample    | note |
| ------ | ---------- | --------- | ---- |
| offset | pagination | ?offset=1 |      |
| max    | max length | ?max=10   | ~100 |

### IF description

- [[GET /api/biography]]
- [[GET /api/profiles/:artist_name]]
- [[GET /api/latest_media/:media_type]]
- [[GET /api/recently_events]]
- [[GET /api/photos/:album_name]]
- [[GET /api/past_events/:event_type]]

### options

- :artist_name  
artist name from artists list
- :media_type
  - sound:soundcloud
  - mix:mixcloud
  - video:youtube,vimeo
  - all: all of medias
- album_name  
Flickr album name
- event_type
  - music: DJ,LIVE,Band,VJ music event
  - Installation: video, sound any art event
  - other: others
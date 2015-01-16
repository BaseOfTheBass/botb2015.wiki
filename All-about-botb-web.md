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

### parameters

| name   | type       | sample    | note |
| ------ | ---------- | --------- | ---- |
| offset | pagination | ?offset=1 |      |
| max    | max length | ?max=10   | ~100 |

- GET /api/profiles/:artist_name
- GET /api/latest_media/:artist_name?/:media_type
- GET /api/latest_event/:event_name?
- GET /api/recently_events
- GET /api/

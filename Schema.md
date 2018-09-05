## Users
| column name | data type | details |
|:------------|:----------|:--------|
| id | integer | not null, unique |
| username | string | not null, unique |
| password_digest | string | not null |
| sesssion_token | string | not null, unique |
| profile_picture_url | string | not null, default|

## Follows
| column name | data type | details |
|:------------|:----------|:--------|
| id | integer | not null, unique |
| follower_id | integer | not null |
| followee_id | integer | not null |

## Songs
| column name | data type | details |
|:------------|:----------|:--------|
| id | integer | not null, unique |
| genre | string | not null |
| description | string | not null |
| availability | boolean | not null, unique |
| artist_id | integer | not null |
| playlist_id | integer | not null |

## Likes
| column name | data type | details |
|:------------|:----------|:--------|
| id | integer | not null, unique |
| liker_id | integer | not null |
| song_id | integer | not null |

## Playlists
| column name | data type | details |
|:------------|:----------|:--------|
| id | integer | not null, unique |
| name | string | not null, unique |
| genre | string | not null |
| release_date | string | not null, unique |
| creator_id | integer | not null |
| release_date | integer | not null |




## Users
|     column name     | data type |      details     |
|:--------------------|:----------|:-----------------|
|          id         |  integer  |                  |
|       username      |   string  | not null, unique |
|    password_digest  |   string  | not null         |
|    session_token    |   string  | not null, unique |
| profile_picture_url |   string  | not null, default|

## Follows
|     column name     | data type |      details     |
|:--------------------|:----------|:-----------------|
|          id         |  integer  |                  |
|      follower_id    |  integer  | not null, unique |
|      followee_id    |  integer  | not null, unique |

## Songs
|  column name | data type |      details     |
|:-------------|:----------|:-----------------|
|      id      |  integer  | not null, unique |
|     genre    |   string  | not null         |
|  description |   string  | not null         |
| availability |  boolean  | not null         |
|   artist_id  |  integer  | not null         |
|  playlist_id |  integer  | not null         |

## Likes
| column name | data type |      details     |
|:------------|:----------|:-----------------|
|      id     |  integer  | not null, unique |
|   liker_id  |  integer  | not null         |
|   song_id   |  integer  | not null         |

## Playlist Memberships
|   column name   | data type |      details     |
|:----------------|:----------|:-----------------|
|        id       |  integer  | not null, unique |
|     song_id     |  integer  | not null         |
|   playlist_id   |  integer  | not null         |

## Playlists
|  column name  | data type |      details     |
|:--------------|:----------|:-----------------|
|       id      |  integer  | not null, unique |
|      name     |  string   | not null, unique |
|     genre     |  string   | not null         |
|  release_date |  string   | not null, unique |
|   creator_id  |  integer  | not null         |

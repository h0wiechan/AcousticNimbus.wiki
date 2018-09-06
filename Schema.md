## Users
|     column name     | data type |       details       |
|:--------------------|:----------|:--------------------|
|          id         |  integer  |                     |
|       username      |   string  | not null, unique    |
|    password_digest  |   string  | not null            |
|    session_token    |   string  | not null, unique    |
| profile_picture_url |   string  | not null, default   |
|       premium       |  boolean  | not null            |
|       history       |   array   | not null, maximum: 5|
Users => Follows => Users => has_many :followers
Users => Follows => Users => has_many :followings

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
|  song_length |  integer  | not null         |
| availability |  boolean  | not null         |
|    artist    |   string  | not null         |
|   artist_id  |  integer  | not null         |
|  playlist_id |  integer  | not null         |
|   file_name  |  string   | not null         |
|   file_size  |  string   | not null         |
Songs => Playlist Memberships => Playlists => belongs_to :original_playlist
Songs => Playlist Memberships => Playlists => has_many :playlist

## Likes
|    column name    | data type |      details     |
|:------------------|:----------|:-----------------|
|         id        |  integer  | not null, unique |
|      liker_id     |  integer  | not null         |
|    likeable_id    |  integer  | not null         |
|   likeable_type   |  integer  | not null         |
Likes => Users => belongs_to :liker
Likes => Songs => belongs_to(/has_one(?)) :song
Likes => Playlists => belongs_to(/has_one(?)) :playlist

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
|      genre    |  string   | not null         |
|      type     |  string   | not null         |
|  availability |  boolean  | not null         |
|  release_date |  string   | not null, unique |
|   creator_id  |  integer  | not null         |
Playlists => Playlist Memberships => Users => belongs_to: :creator

Question: Playlists that a user likes would be automatically added to
his/her playlist list. Any extra data to be implemented to any tables?

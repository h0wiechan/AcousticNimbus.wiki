# Users
|     column name     | data type |       details       |
|:--------------------|:----------|:--------------------|
|          id         |  integer  | p-key               |
|       username      |   string  | not null, unique    |
|    password_digest  |   string  | not null            |
|    session_token    |   string  | not null, unique    |
|       premium       |  boolean  | not null            |
|       history       |   array   | not null, maximum: 5|
### Users => Follows => Users => has_many :followers
### Users => Follows => Users => has_many :followings
### Likes => Users => has_many :likes

# Follows
|     column name     | data type |      details     |
|:--------------------|:----------|:-----------------|
|          id         |  integer  | p-key            |
| followed_account_id |  integer  | not null         |
|      follower_id    |  integer  | not null         |


# Songs
|  column name | data type |      details     |
|:-------------|:----------|:-----------------|
|      id      |  integer  | p-key            |
|     genre    |   string  | not null         |
|  description |   string  |                  |
|  song_length |  integer  | not null         |
| availability |  boolean  | not null         |
|   artist_id  |  integer  | not null, f-key  |
|  playlist_id |  integer  | not null, f-key  |
|   file_name  |  string   | not null         |
|   file_size  |    int    | not null         |
### Songs => Playlists => belongs_to :original_playlist (need this?)
### Songs <=> Playlist Memberships <=> Playlists <=> has_many :playlists
### Likes => Songs => has_many :likes
# Likes
|    column name    | data type |      details     |
|:------------------|:----------|:-----------------|
|         id        |  integer  | p-key            |
|      liker_id     |  integer  | not null, f-key  |
|    likeable_id    |  integer  | not null, f-key  |
|   likeable_type * |  integer  | not null         |
### Likes => Users => belongs_to :liker
### Likes => Songs => belongs_to :song
### Likes => Playlists => belongs_to :playlist

# Playlist Memberships
|   column name   | data type |      details     |
|:----------------|:----------|:-----------------|
|        id       |  integer  | p-key            |
|     song_id     |  integer  | not null, f-key  |
|   playlist_id   |  integer  | not null, f-key  |

# Playlists
|  column name  | data type |      details     |
|:--------------|:----------|:-----------------|
|       id      |  integer  | p-key            |
|      name     |  string   | not null         |
|      genre    |  string   | not null         |
|     purposess   |  string   | not null         |
|  availability |  boolean  | not null         |
|  release_date |  string   | not null         |
|   creator_id  |  integer  | not null, f-key  |
### Songs => Playlists => has_many :songs (need this?)
### Songs <=> Playlist Memberships <=> Playlists <=> has_many :playlists
### Playlists => Playlist Memberships => Users => belongs_to: :creator
### Likes => Playlists => belongs_to :playlist


\* As _likeable_type_ expects an output that would refer to either "song" or "playlist", a playlist would be automatically added to a user's playlist lists after:

(1) the user creates a playlist with his/her own songs OR songs uploaded by other users, OR;

(2) the user liked another playlist.
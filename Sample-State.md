```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "h0wiechan",
        uploadedSongIds: [1, 9],
        playlistsIds: [2, 8],
        likedSongsIds: [3, 7],
        likedPlaylistsIds: [4, 6],
        followersIds: [2, 18],
        followingsIds: [3, 17],
        premium: true,
        history: [1, 2, 3, 4, 5]
        profilePicUrlImgUrl: "https://steamuserimages-a.akamaihd.net/ugc/591412079188382301/E50124932AC09824291576D7E4B4CCE84BEE70A7/"
      }
    },
    songs: {
      1: {
        id: 1,
        genre: "Electronic",
        description: "Bingbang",
        songLength: 200,
        releaseDate: "13/32/3000",
        availability: true,
        artistId: 11,
        playlistId: [3, 17],
        likerIds: [4, 16]
      }
    },
    playlists: {
      1: {
        id: 1,
        name: "Runrunrun",
        genre: "Electronic",
        type: "Workout",
        releaseDate: "13/32/3000",
        creatorId: 1
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },

  session: { currentUserId: 1 }
```
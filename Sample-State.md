# **Spotify Clone**
#### Design Docs Preparation: State Shape

- What resources will I be fetching from the database?
- What else do I need to keep track of in my app? (current user info, form errors, loading spinners, sorting strategies for lists, etc.)
---

# Spotify Sample State

```js
{
  entities: {

    songs: {
      1: {
        id: 1,
        title: "Highway To Hell",
        artist_id: 666,
        album_id: 999,
        duration: 197,
        song_path: "some/path/ACDC_Highway_To_Hell.mp3",
        current_user_added: true, // know if to include in user's Library
        //BONUS:
        // plays: 122040502,
      },
      2: {
        id: 2,
        title: 'Hotline Bling'
        artist_id: 424,
        album_id: 999,
        duration: 132,
        song_path: "some/path/Drake_Hotline_Bling.mp3",
        current_user_added: false,
        //BONUS:
        // plays: 452376223,
      },
      3: {
        id: 3,
        title: "Oops!...I Did It Again",
        ///
      },
    },

    artists: {
      666: {
        id: 666,
        name: "AC/DC",
        album_ids: [999, 232, 102],
        song_ids: [234, 943, 182],
        img_path: "some/path/pics/ac.jpg",
        current_user_follows: true, // show in user library
        //BONUS:
        // related_artists_id: [12, 204, 502],
        // monthly_plays: 122040502,
        // about_id: 341 //join with artist bios/info
      },
      424: {
        id: 424,
        name: "Britney Spears",
        album_ids: [102, 482, 627],
        song_ids: [199, 432, 192],
        img_path: "some/path/bspears.jpg",
        current_user_follows: false,
        //BONUS:
        // related_artists_id: [102, 884, 19],
        // monthly_plays: 1028261,
        // about_id: 341
      }
      182: {
        id: 182
        name: 'Drake'
        ///
      }
    },

    users: {
      11: {
        id: 11,
        username: "music_fan311",
        img_path: "some/path/pic/portrait_1961529.jpg",
        current_user_follows: true,
        playlists_ids: [44, 71, 292], //show if playlist is public
        //BONUS:
        // following_ids: [3, 666, 84],
        // followers_ids: [102, 832, 572]
      }
      23: {
        id: 23,
        username: "rockerrrr666",
        img_path: "some/path/pics/pic-3094042.jpg",
        current_user_follows: false,
        playlists_ids: [154, 592, 182], //show if playlist is public
        //BONUS:
        // following_ids: [53, 917, 12],
        // followers_ids: [38, 128, 927]
      },
      25: {
        id: 25,
        username: "classixxxhunter",
        friends_ids: [23, 11, 84, 43],
        img_path: "some/path/photo/blond-3089486.jpg",
        current_user_follows: false,
        playlists_ids: [102, 856, 964], //show if playlist is public
        //BONUS:
        // following_ids: [91, 24, 12],
        // followers_ids: [912, 64, 831]
      }
    },

    albums: {
      423: {
        id: 423,
        title: "Ride The Lightning",
        artist_id: 29,
        img_path: "some/path/playlist_pics/3089486.jpg",
        current_user_added: false,
        songs_ids: [60, 231, 22, 18, 371],
      },
      234: {
        id: 234,
        title: "Views",
        artist_id: 610,
        img_path: "some/path/playlist_pics/781234.jpg",
        current_user_added: false,
        songs_ids: [23, 432, 93, 123, 123],
      },
      712: {
        id: 712,
        title: "Worlds",
        artist_id: 762,
        img_path: "/some/path/playlist_pics/asdfj123.jpg",
        current_user_added: true,
        songs_ids: [103, 895, 234, 23, 543],
      }

    },

    playlists: {
      1: {
        id: 1,
        title: "TGIF",
        author_id: 29,
        img_path: "some/path/playlist_pics/3089486.jpg",
        current_user_follows: true,
        current_user_owns: true,
        songs_ids: [60, 231, 22, 18, 371],
        //Bonus
        // followers: 122040502
      },
      2: {
        id: 2,
        title: "Chill Study Beats",
        author_id: 610,
        img_path: "some/path/playlist_pics/128732.jpg",
        current_user_follows: false,
        current_user_owns: false,
        songs_ids: [23, 432, 93, 123, 123],
        //Bonus
        // followers: 19282
      },
      3: {
        id: 3,
        title: "House Party",
        author_id: 762,
        img_path: "/some/path/playlist_pics/1272o1nskj.jpg",
        current_user_follows: false,
        current_user_owns: false,
        songs_ids: [103, 895, 234, 23, 543],
        //Bonus
        // followers: 870172
      }

    }
  },

  playback: {
    song_id: 153,
    artist_id: 211,
    song_path: "some/path/awesomesong.mp3",
    img_path: "some/path/pics/coolpic.jpg",
    status: "PLAYING", // [PAUSED, PLAYING, LOADING]
    volume: 0.3,
    mute: true/false,
    current_playback_time: 23, // time <=> 3sec for rewind behavior // 1/6 total_length for playcounter;
    song_queue: [812, 372, 937, 128, 384, 12, 943, 8, 92]
    //BONUS:
    // repeat: true/false,
    // shuffle: true/false,
  }

  errors: {
    session: ["Incorrect username/password combination"],
    playlistForm: ["Playlist title cannot be blank"],
  },

  session: {
    current_user: {
      id: 25,
      username: "classixxxhunter",
      img_path: "/some/path/user_pic.jpeg",
      playlists_ids: [476, 711, 222],
      songs_ids: [983, 234, 543, 1234, 239],
      albums_ids: [1093, 42, 726, 2464, 432],
      artists_ids: [129, 512, 4233, 123, 489],
      //BONUS:
      // premium_user: true/false,
      // following_ids: [91, 24, 12],
      // followers_ids: [912, 64, 831]
    }
  },

  //BONUS:
  ui: {
    loading: true/false //do I need this?? no loading spinners etc
  }
}
```

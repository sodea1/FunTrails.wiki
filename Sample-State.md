# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "billykimba@gmail.com",
        first_name: "Billy",
        last_name: "Kimba",
        bio: "I'm Billy Kimba! I own the racetracks, and you fixed one of em!"
      },
      2: {
        id: 2,
        email: "thomasshelby@gmail.com",
        first_name: "Thomas",
        last_name: "Shelby",
        bio: "For any of you that have any ambition, tomorrow we begin our hike in London"
      }
    },
    trails: {
      24: {
        id: 24,
        longitude: -122,       
        latitude: 38,       
        length: 7.5,       
        difficulty_level: "moderate",       
        elevation_gain: 1,689,       
        route_type: "Point to point",       
        estimated_time: "Est. 3h 40m",       
        description: "Get to know this 7.5-mile loop trail near Mill Valley, California. Generally considered a moderately challenging route, it takes an average of 3 h 40 min to complete. This is a very popular area for hiking and trail running, so you'll likely encounter other people while exploring. The trail is open year-round and is beautiful to visit anytime.",       
        state: "California",       
        city: "Mill Valley"       
      },
      25: {
        id: 25,
        longitude: -120,       
        latitude: 36,       
        length: 9.1,       
        difficulty_level: "moderate",       
        elevation_gain: 1,833,       
        route_type: "Loop",       
        estimated_time: "Est. 4h 18m",       
        description: "Check out this 9.1-mile loop trail near Muir Beach, California. Generally considered a moderately challenging route, it takes an average of 4 h 18 min to complete. This is a popular trail for birding, hiking, and trail running, but you can still enjoy some solitude during quieter times of day. The best times to visit this trail are April through September. Dogs are welcome, but must be on a leash.",       
        state: "California",       
        city: "Marin Headlands"
      }
    },
    reviews: {
        10: {
           id: 10, 
           userId: 11,
           trail_id: 4,
           rating: 4.2,
           description: "I love this trail. Wonderful views.",
           date_hiked: 2021-12-12
        },
        11: {
          id: 11, 
          userId: 1,
          trail_id: 2,
          rating: 5.0,
          description: "I love hiking on this trail. It is a lovely time with my dog.",
          date_hiked: 2020-08-23
      }
    },
    photos: {
      3: {
        id: 3,
        trail_id: 7
      }
    }
  },
  ui: {
    modal: true/false
  },
  errors: {
    login: ["Incorrect username or password."],
    user: ["Password length minimum 6 characters"]
  },
  session: { currentUserId: 11 }
}
```
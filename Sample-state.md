Sample state

This is *extremely* rough, as I don't really understand this yet. It will likely be scrapped and restarted from scratch.


```
{
  entities: {
      users: {
        1: {
          id: 1,
          username: "user1",
        }
        2: {
          id: 2,
          username: "user2",
        }
      },
      routes: {
        1: {
          id: 1,
          name: "route1",
          description: "description1",
          length: 60,
          elevation_gain: 1000,
          type: "bike"
          user_id: 2
        },
        2: {
          id: 2,
          name: "route2"
          description: "description2"
          length: 55,
          elevation_gain: 500,
          type: "bike"
          user_id: 2
        },
        3: {
          id: 3,
          name: "route3"
          description: "description3"
          length: 25.2,
          elevation_gain: 350,
          type: "bike"
          user_id: 1
        }
      
      },
      workouts: {
          id: 1,
            name: "workout1",
            description: "description1",
            length: 60,
            duration: 3.5
            date: 01/01/01
            time_started: 10:00
            time_ended: 12:30
            elevation_gain: 1000,
            type: "bike"
            user_id: 2
            route_id: 3
        },
          2: {
            id: 2,
            name: "route2"
            description: "description2"
            length: 55,
            duration: 3.5
            date: 01/01/01
            time_started: 10:00
            time_ended: 12:30
            elevation_gain: 1000,
            type: "bike"
            user_id: 2
            route_id: 1
          },
          3: {
            id: 3,
            name: "route3"
            description: "description3"
            length: 25.2,
            duration: 3.5
            date: 01/01/01
            time_started: 10:00
            time_ended: 12:30
            elevation_gain: 1000,
            type: "bike"
            user_id: 1
            route_id: 2
          }
      }
  },
  errors: {
    login: ["Incorrect username or password"]
  },
  session: {
    session: { currentUserId: 1}
  }
}
Sample state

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
          polyline: "xxxxx",
          length: 60,
          elevationGain: 1000,
          type: "bike"
          userId: 2
        },
        2: {
          id: 2,
          name: "route2"
          description: "description2",
          polyline: "yyyyy",
          length: 55,
          elevationGain: 500,
          type: "bike"
          userId: 2
        },
        3: {
          id: 3,
          name: "route3"
          description: "description3",
          polyline: "zzzzz",
          length: 25.2,
          elevationGain: 350,
          type: "bike"
          userId: 1
        }
      
      },
      workouts: {
          id: 1,
            name: "workout1",
            description: "description1",
            polyline: "xxxxx",
            length: 60,
            duration: 3.5,
            date: 01/01/01,
            timeStarted: 10:00,
            timeEnded: 12:30,
            elevationGain: 1000,
            type: "bike",
            userId: 2,
            routeId: 3
        },
          2: {
            id: 2,
            name: "route2"
            description: "description2",
            polyline: "xxxxx",
            length: 55,
            duration: 3.5,
            date: 01/01/01,
            timeStarted: 10:00,
            timeEnded: 12:30,
            elevationGain: 1000,
            type: "bike",
            userId: 2,
            routeId: 1
          },
          3: {
            id: 3,
            name: "route3"
            description: "description3",
            polyline: "zzzzz",
            length: 25.2,
            duration: 3.5,
            date: 01/01/01,
            timeStarted: 10:00,
            timeEnded: 12:30,
            elevationGain: 1000,
            type: "bike",
            userId: 1,
            routeId: 2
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
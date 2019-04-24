```javascript
{
  entities: {
    users: {
      id: 444,
      username: "thesimpledev"
    },

    projects: {
      17: {
        id: 17,
        title: "PivotTrack"
      },
      27: {
        id: 27,
        title: "TripMates"
      }
    },

    stories: {
      52: {
        description: "",
        id: 52,
        order: 1,
        points: 3,
        status: "Not started",
        title: "User sign up",
        type: "Feature",
        workflow: "Icebox"
      },
      53: {
        description: "",
        id: 53,
        order: 2,
        points: 3,
        status: "Not started",
        title: "User login in",
        type: "Feature",
        workflow: "Backlog"
      },
    }
  },

  errors: {
    projects: ["The project name you entered is already taken"],
    sessions: ["This email address already exists"],
    stories:  ["Please enter a story title"],
    users:    ["Invalid username/password"]
  },

  session: {
    id: 444
  }
}
````
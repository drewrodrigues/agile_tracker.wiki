```javascript
{
  entities: {
    user: {
      id: 444,
      email: "drew@example.com",
      session_token "6BbW0pxO0YENxn38HMUbcQ=="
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
    }

    stories: {
      52: {
        description: "",
        id: 52,
        order: 1,
        points: 3,
        status: "Not started",
        title: "User sign up",
        type: "Feature",
        workflow_id: 1
      },
      53: {
        description: "",
        id: 53,
        order: 2,
        points: 3,
        status: "Not started",
        title: "User login in",
        type: "Feature",
        workflow_id: 1
      },
    }
  },
  errors: {
    projects: ["The project name you entered is already taken"],
    sessions: ["This email address already exists"],
    stories: ["Please enter a story title"],
    users: []
}
````
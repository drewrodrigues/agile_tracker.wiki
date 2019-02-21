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
    },

    workflows: {
      1: {
        id: 1,
        order: 1,
        project_id: 17,
        title: "Backlog",
        story_ids: [52, 53]
      },
      2: {
        id: 2,
        order: 2,
        project_id: 17,
        title: "Icebox",
        story_ids: []
      },
      3: {
        id: 3,
        order: 3,
        project_id: 17,
        title: "Current",
        story_ids: []
      },
      4: {
        id: 4,
        order: 4,
        project_id: 17,
        title: "Done",
        story_ids: []
      }
    }
  },
  errors: ['Story title must exist']
}
````
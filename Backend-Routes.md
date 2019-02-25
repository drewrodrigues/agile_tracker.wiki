### Root Page
* `GET /` - `StaticPagesController#root`

### API Endpoints
#### `sessions`
* `POST /api/session` sign in
* `DELETE /api/session` sign out

#### `projects`
> User sign in required
* `POST /api/projects` creates a project
* Project must belong to current user
  * `PUT /api/projects/:id` updates project with `id`
  * `GET /api/projects` get all of the current user's projects
  * `DELETE /api/projects/:id` delete the project with `id`

#### `stories`
> User sign in required
* Project must belong to user
  * `POST /api/projects/:project_id/stories` create story under a project with `projectId`
* Story must belong to user
  * `PUT /api/stories/:id` updates story with `id`
  * `DELETE /api/stories/:id` delete story with `id`

#### `users`
* `POST api/users` sign up
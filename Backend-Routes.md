### Root Page
* `GET /` - `StaticPagesController#root`

### API Endpoints
#### `sessions`
* `POST /api/session` sign in
* `DELETE /api/session` sign out

#### `projects`
* `GET /api/projects` get all of the current user's projects
* `GET /api/projects/:id` gets project with all associated 
`stories`
* `POST /api/projects` creates a project
* `PUT /api/projects/:id` updates project with `id`
* `DELETE /api/projects/:id` delete the project with `id`

#### `stories`
* `POST /api/projects/:project_id/stories` create story under a project with `project_id`
* `PUT /api/stories/:id` updates story with `id`
* `DELETE /api/stories/:id` delete story with `id`

#### `users`
* `POST api/users` sign up
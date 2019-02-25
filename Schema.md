### `projects`
| column | data type | details |
| --- | :---: | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null, unique: `scope: user` |
| `user_id` | integer | not null, foreign key, indexed |

* `user_id` references `users` table
* `title` index should be unique within user scope

### `stories`
| column | data Type | details |
| --- | :---: | --- |
| `id` | integer | not null, primary key |
| `description` | string | not null, default `""` |
| `order` | integer |  not null |
| `points` | integer | not null, default: `Unestimated` |
| `project_id` | integer | not null, foreign key, indexed |
| `status` | string | not null, default: `Not started` |
| `title` | string | not null |
| `type` | string | not null, default: `Feature` |
| `workflow` | string | not null |

* `project_id` references `projects` table

### `users`
| column | data Type | details |
| --- | :---: | --- |
| `id` | integer | not null, primary key |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique, indexed |
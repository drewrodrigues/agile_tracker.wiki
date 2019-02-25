#### `Projects`
| Column | Data Type | Details |
| --- | --- | --- |
| `id` | Integer | Primary key, Not null |
| `title` | String | Not null, unique(scope: user_id) |
| `user_id` | Integer | Foreign key, not null, index |

#### `Stories`
| Column | Data Type | Details |
| --- | --- | --- |
| `id` | Integer | Primary key, not null |
| `description` | String | Not null, default("") |
| `order` | Integer |  Not null |
| `points` | Integer | Not null, default("Unestimated") |
| `project_id` | Integer | Foreign key, not null|
| `status` | String | Not null, default("Not started") |
| `title` | String | Not null |
| `type` | String | Not null, default("Feature") |
| `workflow` | String | Not null, index |

#### `Users`
| Column | Data Type | Details |
| --- | --- | --- |
| `id` | Integer | Primary key, not null |
| `email` | String | Not null, unique, index |
| `password_digest` | String | Not null |
| `session_token` | String | Not null, unique, index |
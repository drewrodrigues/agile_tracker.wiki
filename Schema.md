### `Projects`
| Column | data type | details |
| --- | :---: | --- |
| `id` | Integer | Not null, primary key |
| `title` | String | Not null, unique: `scope: user` |
| `user_id` | Integer | Not null, foreign key, indexed |

* `user_id` references `Users` table
* `title` index should be unique within user scope

### `Stories`
| Column | Data Type | Details |
| --- | :---: | --- |
| `id` | Integer | Not null, primary key |
| `description` | String | Not null, default `""` |
| `order` | Integer |  Not null |
| `points` | Integer | Not null, default: `Unestimated` |
| `project_id` | Integer | Not null, foreign key, indexed |
| `status` | String | Not null, default: `Not started` |
| `title` | String | Not null |
| `type` | String | Not null, default: `Feature` |
| `workflow` | String | Not null |

* `project_id` references `Project` table

### `Users`
| Column | Data Type | Details |
| --- | :---: | --- |
| `id` | Integer | Not null, primary key |
| `email` | String | Not null, unique, indexed |
| `password_digest` | String | Not null |
| `session_token` | String | Not null, unique, indexed |
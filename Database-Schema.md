# Database Tables

### `users`
| column            | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username`, `email`, `session_token` `unique: true`

### `listings`
| column       | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `author_id`  | integer   | not null, foreign key |
| `title`      | string    | not null, indexed     |
| `body`       | text      | not null, indexed     |
| `price`      | integer   | not null, indexed     |
| `offer`      | boolean   | not null              |
| `condition`  | string    | not null, indexed     |
| `color`      | string    | not null, indexed     |
| `rarity`     | string    | not null, indexed     |
| `types`      | string    | not null, indexed     |
| `mana`       | integer   | indexed               |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

+ index on `title`, `body`, `price`, `condition`, `color`, `rarity`, `types`, `mana`
+ `author_id` references `users`

### `comments`
| column       | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `list_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `author_id`, `list_id`
+ `author_id` referances `users`
+ `list_id` referances `listings`
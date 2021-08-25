# Database Tables

## Listings
| column     | data type | details               |
|------------|-----------|-----------------------|
| id         | integer   | not null, primary key |
| author_id  | integer   | not null, foreign key |
| title      | string    | not null, indexed     |
| body       | text      | not null, indexed     |
| price      | integer   | not null, indexed     |
| colors     | string    | not null, indexed     |
| rarity     | string    | not null, indexed     |
| types      | string    | not null, indexed     |
| mana       | integer   | indexed               |
| created_at | datetime  | not null              |
| updated_at | datetime  | not null              |
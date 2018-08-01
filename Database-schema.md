# Database schema
# `users`

column name         |   data type      |     details
--------------------|-----------------|------------------------------:
`id`                 | integer               | not null, primary key
`username`           | string                  | not null
`email`              | string                  | not null, indexed, unique
`password_digest`    | string                  | not null
`session_token`      | string                  | not null, indexed, unique
`created_at`         | datetime                  | not null
`updated_at`         | datetime                  | not null

* index on `username, unique: true`
* index on `session_token, unique: true`

# `routes`

column name         |   data type       |    details
--------------------|-----------------|-----------------------------:
`id`                 | integer             | not null, primary key
`name`                |  string              | not null
`description`        |  string           | not null
`length`          |  float              | not null
`elevation gain`      |   float     | not null
`type`              |  string        | not null, indexed
`user_id`           |   integer          | not null, indexed, foreign key
`created_at`         |  datetime              | not null
`updated_at`         |  datetime               | not null

* `user_id` references `users`
* index on `user_id`
* index on `type`


# `workouts`

column name         |   data type        |   details
--------------------|-----------------|--------------------------------------:
`id`                 | integer               | not null
`name`            |  string                 | not null
`description`      |   string                | not null
`type`            |  string                 | not null, indexed
`date`            |   datetime                 | not null
`time started`            |  datetime                  | not null
`time ended`            |   datetime                 | not null
`duration`        |  float                 | not null
`length`          |  float                 | not null
`user_id`           |  integer                | not null, indexed, foreign key
`route_id`           |  integer                 | not null, indexed, foreign key
`created_at`         | datetime                  | not null
`updated_at`         |  datetime                 | not null

* `user_id` references `users`
* `route_id` references `route`
* index on `user_id`
* index on `route_id`
* index on `type`

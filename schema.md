# Postgres Database Schema

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              |    integer    | not null, primary key     |
| `username`        |     string    | not null, indexed, unique |
| `email`           |     string    | not null, indexed, unique |
| `password_digest` |     string    | not null                  |
| `session_token`   |     string    | not null, indexed, unique |
| `created_at`      |    datetime   | not null                  |
| `updated_at`      |    datetime   | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many comments`
* `has_many saved_recipes through recipes`

## `recipes`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            |    integer    | not null, primary key     |
| `dish_name`     |     string    | not null, indexed, unique |
| `cook_time`     |     string    | not null                  |
| `description`   |      text     | not null                  |
| `author`        |     string    | not null                  |
| `yield`         |     string    | not null                  |
| `created_at`    |    datetime   | not null                  |
| `updated_at`    |    datetime   | not null                  |

* index on `dish_name, unique: true`
* `has_many ingredients`
* `has_many steps`

## `ingredients`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              |    integer    | not null, primary key          |
| `recipe_id`       |    integer    | not null, indexed, foreign key |
| `amount`          |     string    |                                |
| `ingredient_name` |     string    | not null                       |
| `created_at`      |    datetime   | not null                       |
| `updated_at`      |    datetime   | not null                       |

* `recipe_id` references `recipes`
* index on `recipe_id`
* `belongs to recipe`

## `steps`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `recipe_id`     |    integer    | not null, indexed, foreign key |
| `order_number`  |    integer    | not null                       |
| `content`       |      text     | not null                       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

* `recipe_id` references `recipes`
* index on `recipe_id`
* `belongs to recipe`

## `comments`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `recipe_id`     |    integer    | not null, indexed, foreign key |
| `user_id`       |    integer    | not null, indexed, foreign key |
| `content`       |      text     | not null                       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

* `recipe_id` references `recipes`
* `user_id` references `users`
* index on `recipe_id`
* index on `user_id`
* `belongs to recipe`
* `belongs to user`

## `saves`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `recipe_id`     |    integer    | not null, indexed, foreign key |
| `user_id`       |    integer    | not null, indexed, foreign key |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

* `recipe_id` references `recipes`
* `user_id` references `users`
* index on `recipe_id`
* index on `user_id`
* `belongs_to user through recipes`

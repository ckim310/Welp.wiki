# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `zipcode`         | integer   | not null                  |
| `email`           | string    | not null, indexed, unique |
| `birthday_month`  | integer   | not null                  |    
| `birthday_day`    | integer   | not null                  |
| `birthday_year`   | integer   | not null                  |      
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `session_token, unique: true`
+ user has_many reviews, reactions, bookmarks

## `businesses`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `zipcode`         | integer   | not null                  |
| `address`         | string    | not null                  |
| `city`            | string    | not null                  |
| `state`           | string    | not null                  |
| `phone_number`    | string    | not null                  |
| `latitude`        | float     | not null                  |
| `longitude`       | float     | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ businesses has_many reviews

## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | text      | not null                       |
| `rating`             | integer   | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `business_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `business_id` references `businesses`
+ index on `author_id`
+ index on `business_id`
+ index on `[:author_id, :business_id], unique: true`
+ reviews belongs_to users and businesses
  
## `reactions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `reaction_type`   | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `review_id`       | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `review_id` references `reviews`
+ index on `[:user_id, :reaction_type], unique: true`
+ index on `:user_id`
+ reactions belong_to users and reviews

## `Bookmarks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `business_id`     | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `business_id` references `businesses`
+ index on `[:business_id, :user_id], unique: true`
+ index on `:user_id`
+ bookmarks is a join table for users and businesses
# Database Schema

![](sangha.wiki/images/Sangha.png)

## `USERS`

| column name       |  data type  |  details                           |
|:------------------|:-----------:|:-----------------------------------|
| `id`              |  integer    | not null, primary key              |
| `username`        |  string     | not null, unique                   |
| `first_name`      |  string     | not null                           |
| `last_name`       |  string     | not null                           |
| `email`           |  string     | not null, unique                   |
| `profile_image`   |  string     | nullable, unique                   |
| `is_teacher`      |  boolen     | not null, default=false            |
| `hashedPassword`  |  string     | not null                           |

* Unique index on userName
* Unique index on email
* Unique index on profileImage
* Users have a One to Many relationship with Classes
* Users have a Many to Many relationship with Classes through userClasses
* Users have a One to Many relationship with Reviews
* Users have a Many to Many relationship with Reviews through Classes
* Users have a One to Many relationship with Messages
* Users have a Many to Many relationship with other Users through Messages
* Users have a Many to Many relationship with Follows through `followed_id`
* Users have a Many to Many relationship with Follows through `follower_id`


## `CLASSES`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `location_id`     |  integer     | not null, foreign key              |
| `user_id`         |  integer     | not null, foreign key              |
| `name`            |  string      | not null                           |
| `type`            |  string      | not null                           |
| `class_image`     |  string      | not null                           |
| `time`            |  datetime    | not null                           |
| `description`     |  string(1000)| not null                           |
| `price`           |  integer     | not null                           |
| `created_at`      |  timestamp   | not null                           |
| `updated_at`      |  timestamp   | not null                           |

* Column `location_id` references Locations table
* Column `user_id` references Users table
* Classes have a Many to One relationship with Users
* Classes have a Many to Many relationship with Users through userClasses
* Classes have a Many to One relationship with Locations
* Classes have a Many to Many relationship with Reviews (db.table(class_reviews))


## `USER CLASSES`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `user_id`         |  integer     | not null, foreign key              |
| `class_id`        |  integer     | not null, foreign key              |
| `review_id`        |  integer     | not null, foreign key              |


## `MESSAGES`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `sender_id`       |  integer     | not null, foreign key              |
| `receiver_id`     |  integer     | not null, foreign key              |
| `message`         |  string(200) | not null                           |
| `timestamp`       |  datetime    | not null                           |

* Column `sender_id` references Users table
* Column `receiver_id` references Users table
* Messages have a Many to One relationship with Users
* Messages have a Many to Many relationship with Users through `sender_id`
* Messages have a Many to Many relationship with Users through `receiver_id`


## `REVIEWS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `user_id`         |  integer     | not null, foreign key              |
| `class_id`        |  integer     | not null, foreign key              |
| `comment`         |  string(500) | not null                           |
| `created_at`      |  timestamp   | not null                           |
| `updated_at`      |  timestamp   | not null                           |

* Column `user_id` references Users table
* Column `class_id` references Classes table
* Reviews have a Many to One relationship with Users
* Reviews have a Many to One relationship with Classes


## `FOLLOWS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `followed_id`     |  integer     | not null, foreign key              |
| `follower_id`     |  integer     | not null, foreign key              |
| `createdAt`       |  timestamp   | not null                           |
| `updatedAt`       |  timestamp   | not null                           |

* Column `followed_id` references Users table 
* Column `follower_id` references Users table 


## `LOCATIONS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `long`            |  decimal     | not null                           |
| `lat`             |  decimal     | not null                           |
| `city`            |  string      | not null                           |
| `state`           |  string(2)   | not null                           |
| `country`         |  string(50)  | not null                           |

* Locations have a One to Many relationship with Classes
* Locations have a Many to Many relationship with Classes through `location_id`
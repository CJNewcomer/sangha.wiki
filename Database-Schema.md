# Database Schema

## `STUDENTS`

| column name       |  data type  |  details                           |
|:------------------|:-----------:|:-----------------------------------|
| `id`              |  integer    | not null, primary key              |
| `userName`        |  string     | not null, unique                   |
| `firstName`       |  string     | not null                           |
| `lastName`        |  string     | not null                           |
| `profileImage`    |  string     | nullable, unique                   |
| `email`           |  string     | not null, unique                   |
| `hashedPassword`  |  string     | not null                           |

* Unique index on userName
* Unique index on email
* Unique index on profileImage


## `TEACHERS`

| column name       |  data type  |  details                           |
|:------------------|:-----------:|:-----------------------------------|
| `id`              |  integer    | not null, primary key              |
| `userName`        |  string     | not null, unique                   |
| `firstName`       |  string     | not null, unique                   |
| `lastName`        |  string     | not null, unique                   |
| `profileImage`    |  string     | nullable, unique                   |
| `email`           |  string     | not null, unique                   |
| `hashedPassword`  |  string     | not null                           |

* Unique index on userName
* Unique index on email
* Unique index on profileImage


## `CLASSES`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `locationId`      |  integer     | not null, foreign key              |
| `teacherId`       |  integer     | not null, foreign key              |
| `name`            |  string      | not null                           |
| `type`            |  string      | not null                           |
| `classImage`      |  string      | not null                           |
| `time`            |  datetime    | not null                           |
| `description`     |  string(1000)| not null                           |
| `price`           |  integer     | not null                           |
| `created_at`      |  timestamp   | not null                           |
| `updated_at`      |  timestamp   | not null                           |



## `MESSAGES`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `senderId`        |  integer     | not null, foreign key              |
| `receiverId`      |  integer     | not null, foreign key              |
| `message`         |  string(200) | not null                           |
| `timestamp`       |  datetime    | not null                           |


## `REVIEWS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `studentId`       |  integer     | not null, foreign key              |
| `classId`         |  integer     | not null, foreign key              |
| `teacherId`       |  integer     | not null, foreign key              |
| `comment`         |  string(500) | not null                           |
| `created_at`      |  timestamp   | not null                           |
| `updated_at`      |  timestamp   | not null                           |



## `FOLLOWS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `studentId`       |  integer     | not null, foreign key              |
| `teacherId`       |  integer     | not null, foreign key              |
| `followId`        |  integer     | not null, foreign key              |
| `createdAt`       |  timestamp   | not null                           |
| `updatedAt`       |  timestamp   | not null                           |



## `LOCATIONS`

| column name       |  data type   |  details                           |
|:------------------|:------------:|:-----------------------------------|
| `id`              |  integer     | not null, primary key              |
| `long`            |  decimal     | not null                           |
| `lat`             |  decimal     | not null                           |
| `city`            |  string      | not null                           |
| `state`           |  string(2)   | not null                           |
| `country`         |  string(50)  | not null                           |
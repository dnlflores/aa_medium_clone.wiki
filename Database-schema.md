# `users`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| username | varchar | not null |
| email | varchar | not null, indexed, unique |
| hashedPassword | varchar | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* index on `email, unique:true`

# `shorts`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| title | varchar | not null |
| content | text | not null |
| userId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp |not null |
* `userId` references `users` table

# `comments`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| content | text | not null |
| userId | integer | not null, foreign key |
| shortId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `shortId` references `shorts` table

# `likes`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, indexed, foreign key |
| shortId | integer | not null, indexed, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `shortId` references `shorts` table
* Unique indexed on `[userId, shortId]`

# `follows`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| followerId | integer | not null, foreign key |
| followedId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `followerId` references `users` table
* `followedId` references `users` table

![database schema picture](https://github.com/dnlflores/aa_medium_clone/blob/main/resources/Screen%20Shot%202021-11-11%20at%202.21.28%20PM.png#)
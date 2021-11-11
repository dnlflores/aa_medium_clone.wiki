# Database schema
## `users`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| username | varchar | not null |
| email | varchar | not null, indexed, unique |
| hashedPassword | varchar ||
| createdAt | timestamp | not null |
|updatedAt| timestamp |not null |

## `shorts`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| content | text | not null |
| userId | varchar | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp |not null |

## `comments`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| content | text | not null |
| userId | integer | not null, foreign key |
| shortID | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## `likes`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| shortID | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## `follows`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| followerId | integer | not null, foreign key |
| followedId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

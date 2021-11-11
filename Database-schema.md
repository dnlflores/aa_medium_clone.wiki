# Database schema
## `users`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| username | varchar | not null |
|email| varchar | not null, indexed, unique |
|hashedPassword| varchar ||
|createdAt| timestamp | not null |
updatedAt| timestamp |not null |
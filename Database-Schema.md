# Users

|column name    |data type   |details              |
|---|---|---|
|id	        |integer  |not null, primary key   |
|username       |string   |not null, indexed, unqiue    |
|firstname      |string   |not null,     |
|lastname       |string   |not null,     |
|email	        |string   |not null, indexed, unqiue    |
|password_digest|string   |not null   |
|session_token  |string   |not null, indexed, unique   |
|zipcode        |integer  |not null   |
|birthday       |date     |   |
|created_at     |datetime |not null   |
|updated_at     |datetime |not null   |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unqiue: true`

# Businesses

|column name    |data type   |details              |
|---|---|---|
|id	        |integer  |not null, primary key   |
|name           |string   |not null, indexed, unqiue|
|address        |string   |not null|
|category       |string   |not null|
|phone          |integer  |not null|
|website        |string   |        |
|created_at     |datetime |not null|
|updated_at     |datetime |not null|
* index on `name, unique: true`

# Reviews

|column name    |data type   |details              |
|---|---|---|
|id	        |integer  |not null, primary key |
|rating         |integer  |not null|
|description    |text     |   |
|user_id        |integer  |not null, indexed   |
|business_id    |integer  |not null, indexed   |
|created_at     |datetime |not null   |
|updated_at     |datetime |not null   |
* `user_id` references `users`
* index on `user_id`


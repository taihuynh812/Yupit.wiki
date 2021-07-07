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
|created_at     |datetime |not null   |
|updated_at     |datetime |not null   |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unqiue: true`
* has_many `reviews`

# Businesses

|column name    |data type   |details              |
|---|---|---|
|id	        |integer  |not null, primary key   |
|name           |string   |not null, indexed, unqiue|
|address        |string   |not null|
|city           |string   |not null|
|state          |string   |not null|
|zipcode        |integer  |not null|
|phone          |integer  |not null|
|website        |string   |        |
|lat            |float    |not null|
|long           |float    |not null|
|created_at     |datetime |not null|
|updated_at     |datetime |not null|
* index on `name, unique: true`
* has_many `reviews`
* has_many `business_categories`
* has_many `categories`

# Categories

|column name    |data type   |details              |
|---|---|---|
|id	        |integer  |not null, primary key   |
|category       |string   |not null |
* has_many `business_categories`
* has_many `businesses`

# Business_Categories

|column name    |data type   |details              |
|---|---|---|
|id	        |integer  |not null, primary key   |
|business_id    |integer  |not null, indexed |
|category_id    |integer  |not null, indexed |

* belongs_to `business`
* belongs_to `category`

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
* index on `user_id`
* index on `business_id`
* belongs_to `business`
* belongs_to `user`

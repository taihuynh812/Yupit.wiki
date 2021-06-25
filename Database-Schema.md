users

|column name     | data type | details                  |
| :______________| :___      | :___                     |
|id	         |integer    |not null, primary key     |
|username        |string     |not null, indexed, unqiue |
|email	         |string     |not null, indexed, unique |
|password_digest |string     |not null                  |
|session_token   |string     |not null, indexed, unique |
|zipcode         |interger   |not null                  |
|birthday        |date	     |                          |
|created_at      |datetime   |not null                  |
|updated_at      |datetime   |not null                  |


|column name    |data type   |details              |
|---|---|---|
|id	        |integer  |not null, primary key   |
|username       |string   |not null, indexed, unqiue    |
|email	        |string   |not null, indexed, unqiue    |
|password_digest|string   |not null   |
|session_token  |string   |not null, indexed, unique   |
|zipcode        |integer  |not null   |
|birthday       |date     |   |
|created_at     |datetime |not null   |
|updated_at     |datetime |not null   |

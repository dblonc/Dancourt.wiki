## users
|      column name       |      data type     |      details                       |
|------------------------|--------------------|------------------------------------|
|     id                 |     integer        |     not null, primary   key        |
|     username           |     string         |     not null, indexed,   unique    |
|     email              |     string         |     not null, indexed,   unique    |
|     password_digest    |     string         |     not null                       |
|     session_token      |     string         |     not null, indexed,   unique    |
|     created_at         |     datetime       |     not null                       |
|     updated_at         |     datetime       |     not null                       |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## servers
|      column name     |      data type     |      details                       |
|----------------------|--------------------|------------------------------------|
|     id               |     integer        |     not null, primary   key        |
|     servername       |     string         |     not null, unique               |
|     description      |     string         |     not null, unique               |
|     owner_id         |     integer        |     not null, indexed,   unique    |
|     created_at       |     datetime       |     not null                       |
|     updated_at       |     datetime       |     not null                       |
	
* `owner_id` references `users`
* index on `owner_id`

## channels

|      column name     |      data type     |      details                       |
|----------------------|--------------------|------------------------------------|
|     id               |     integer        |     not null, primary   key        |
|     description      |     string         |     not null, unique               |
|     channelname      |     string         |     not null, unique               |
|     messages         |     body           |     not null                       |
|     hostserver_id    |     integer        |     not null, indexed,   unique    |
|     created_at       |     datetime       |     not null                       |
|     updated_at       |     datetime       |     not null                       |

* `hostserver_id` references users
* index on `hostserverd_id`

## membership
|      column name     |      data type     |      details                       |
|----------------------|--------------------|------------------------------------|
|     id               |     integer        |     not null, primary   key        |
|     user_id          |     integer        |     not null, unique               |
|     server_id        |     integer        |     not null, unique               |


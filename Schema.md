# NON-JOINS TABLES
## `users`
| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| username        | string    | null: false, add_index               |
| email           | string    | null: false, add_index, unique: true |
| password_digest | string    | null: false                          |
| session_token   | string    | null: false, add_index, unique: true |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

## `messages`
| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| body            | text      | null: false                          |
| author_id       | integer   | null: false, add_index               |
| channel_id      | integer   | null: false, add_index               |
| parent_id       | integer   | add_index                            |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

* Messages can be posted to either channels or in direct message channels

## `channels`

| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| name            | string    | null: false, add_index (?)           |
| owner_id        | integer   | null: false, add_index               |
| is_private      | boolean   |                                      |
| is_dm           | boolean   | null: false                          |
| workspace_id    | integer   | null: false, add_index               |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

* Channels can be public, private, or direct messages
* `is_private` null if direct message

## `workspaces`
| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| name            | string    | null: false, add_index (?)           |
| admin_id        | integer   | null: false, add_index (?)           |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

# JOINS TABLES
## `channel-users`
| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| user_id         | integer   | null: false, add_index               |
| channel_id      | integer   | null: false, add_index               |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

* Connects users to channels (public, private, DMs)

## `workspace-users`
| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| user_id         | integer   | null: false, add_index               |
| channel_id      | integer   | null: false, add_index               |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

* May not be necessary if channels have `has_many :users` association

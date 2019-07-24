# NON-JOINS TABLES
## Users
| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| username        | string    | null: false, add_index               |
| email           | string    | null: false, add_index, unique: true |
| password_digest | string    | null: false                          |
| session_token   | string    | null: false, add_index, unique: true |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

## Messages
| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| body            | text      | null: false                          |
| author_id       | integer   | null: false, add_index               |
| channel_id      | integer   | null: false, add_index               |
| parent_id       | integer   | add_index                            |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

## Channels

| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| name            | string    | null: false, add_index (?)           |
| owner_id        | integer   | null: false, add_index               |
| is_private      | boolean   | null: false                          |
| session_token   | string    | null: false, add_index, unique: true |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

## Direct Messages
| col_name        | data_type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | primary key, null: false             |
| name            | string    | null: false, add_index (?)           |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

## Workspaces


# JOINS TABLES
# Channel-Users

# Workspace-Users


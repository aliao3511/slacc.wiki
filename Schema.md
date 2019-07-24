# NON-JOINS TABLES
## Users
| col_name        | data_type |                              details |
|-----------------|:---------:|-------------------------------------:|
| id              |  integer  |             primary key, null: false |
| username        |   string  |               null: false, add_index |
| email           |   string  | null: false, add_index, unique: true |
| password_digest | string    | null: false                          |
| session_token   | string    | null: false, add_index, unique: true |
| created_at      | datetime  | null: false                          |
| updated_at      | datetime  | null: false                          |

## Messages

## Channels

## Direct Messages

## Workspaces

# JOINS TABLES
# Channel-Users

# Workspace-Users


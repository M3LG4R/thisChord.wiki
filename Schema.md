# **Users**

| username        | string    | null false, unique |
|-----------------|-----------|--------------------|
| session_token   | string    | null false, unique |
| password_digest | string    | null false, unique |
| id              | integer   | null false, unique |
| created_at      | timestamp |                    |
| updated_id      | timestamp |                    |
|                 |           |                    |

# **Servers**

| id          | integer   | null false, unique |
|-------------|-----------|--------------------|
| name        | string    | null false, unique |
| owner_id    | integer   | null false, unique |
| created_at  | timestamp |                    |
| updated_id  | timestamp |                    |
| mod_id      | integer   | maybe              |
| public      | boolean   |                    |
| id          | integer   |                    |


# **Messages**

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| body       | string    | null false, unique |
| author_id  | integer   | null false, unique |
| id         | integer   |                    |
| created_at | timestamp |                    |
| updated_id | timestamp |                    |
| server_id  | integer   |                    |

# **Channels**

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| title      | string    | null false, unique |
| server_id  | integer   | null false, unique |
| id         | integer   |                    |
| created_at | timestamp |                    |
| updated_id | timestamp |                    |
| server_id  | integer   |                    |

# **Server Memberships**
- Joins table between servers and users

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| id         | integer   |                    |
| server_id  | integer   | null false         |
| user_id    | integer   | null false,        |
| created_at | timestamp |                    |
| updated_id | timestamp |                    |

unique[user_id, server_id]

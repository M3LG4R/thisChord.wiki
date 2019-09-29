# **Users**

| id         | integer        | null false, unique |
|-----------------|-----------|--------------------|
| email           | string    | null false, unique |
| username        | string    | null false, unique |
| session_token   | string    | null false, unique |
| password_digest | string    | null false, unique |
| created_at      | datetime  |                    |
| updated_id      | timestamp |                    |
|                 |           |                    |

# **Servers**

| id          | integer   | null false, unique |
|-------------|-----------|--------------------|
| name        | string    | null false, unique |
| owner_id    | integer   | null false, unique |
| created_at  | datetime  |                    |
| updated_at  | datetime  |                    |
| public      | boolean   |                    |



# **Messages**

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| body       | string    | null false, unique |
| author_id  | integer   | null false, unique |
| created_at | timestamp |                    |
| updated_id | timestamp |                    |
| channel_id  | integer  |                    |

# **Channels**

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| title      | string    | null false, unique |
| server_id  | integer   | null false, unique |
| id         | integer   |                    |
| created_at | timestamp |                    |
| updated_id | timestamp |                    |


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

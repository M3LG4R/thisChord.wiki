# **Users**

| id         | integer        | null false, unique |
|-----------------|-----------|--------------------|
| email           | string    | null false, unique |
| username        | string    | null false, unique |
| session_token   | string    | null false, unique |
| password_digest | string    | null false, unique |
| image_url       | string    |                    |
| created_at      | datetime  |                    |
| updated_at      | datetime  |                    |
|                 |           |                    |

# **Servers**

| id          | integer   | null false, unique |
|-------------|-----------|--------------------|
| name        | string    | null false, unique |
| owner_id    | integer   | null false, unique |
| created_at  | datetime  |                    |
| updated_at  | datetime  |                    |
| public      | boolean   |                    |
| image_url   | string    |                    |
| invite_code | string    | unique             |



# **Messages**

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| body       | string    | null false, unique |
| author_id  | integer   | null false, unique |
| created_at | datetime  |                    |
| updated_at | datetime  |                    |
| channel_id  | integer  |                    |

# **Channels**

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| title      | string    | null false, unique |
| server_id  | integer   | null false, unique |
| created_at | timestamp |                    |
| updated_at | timestamp |                    |


# **Server Memberships**
- Joins table between servers and users

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| id         | integer   |                    |
| server_id  | integer   | null false         |
| user_id    | integer   | null false,        |
| created_at | timestamp |                    |
| updated_at | timestamp |                    |

unique[user_id, server_id]


# **Direct Messages**

| id           | integer   | null false, unique |
|------------  |-----------|--------------------|
| body         | string    | null false         |
| author_id    | integer   | null false         |
| recipient_id | integer   | null false         |
| created_at   | timestamp |                    |
| updated_at   | timestamp |                    |


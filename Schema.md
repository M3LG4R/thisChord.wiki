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
| invite_link | string    | null false, unique |
| member_id     | integer | null false, unique |
| owner_id    | integer   | null false, unique |
| created_at  | timestamp |                    |
| updated_id  | timestamp |                    |
| mod_id      | integer   | maybe              |
| public      | boolean   |

# **Messages**

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| body       | string    | null false, unique |
| author_id  | integer   | null false, unique |
|            | integer   |                    |
| created_at | timestamp |                    |
| updated_id | timestamp |                    |
| server_id  | integer   |                    |

# **Channels**

| id         | integer   | null false, unique |
|------------|-----------|--------------------|
| title      | string    | null false, unique |
| server_id  | integer   | null false, unique |
|            | integer   |                    |
| created_at | timestamp |                    |
| updated_id | timestamp |                    |
| server_id  | integer   |                    |
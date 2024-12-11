Script DB DrawIO
```sql

Table users {
  id SERIAL [primary key] // Unique identifier for the user
  email VARCHAR(255) [unique, not null] // User email address (must be unique)
  name VARCHAR(100) [not null] // User name
  password VARCHAR(255) [not null] // User hashed password
}

Table groups {
  id SERIAL [primary key] // Unique identifier for the group
  name VARCHAR(100) [not null] // Group name
}

Table users_groups {
  user_id INT [ref: > users.id, not null] // References the user
  group_id INT [ref: > groups.id, not null] // References the group
}

Table user_friendships {
  id SERIAL [primary key] // Unique identifier for the friendship
  user_id INT [ref: > users.id, not null] // The user initiating the friendship
  friend_id INT [ref: > users.id, not null] // The friend in the relationship
  state VARCHAR(20) [not null] // Friendship status (e.g., 'pending', 'accepted', 'blocked')
  can_view_private BOOLEAN [default: false] // Can the friend view private information
  created_at DATETIME // Timestamp when the friendship was created
}

Table emergency_information {
  id SERIAL [primary key] // Unique identifier for the emergency information
  is_private BOOLEAN [default: false] // Whether the information is private
  title VARCHAR(100) [not null] // Title of the information
  content TEXT [not null] // Detailed content of the information
  country VARCHAR(100) [not null] // Country related to the information
  user_id INT [ref: > users.id, not null] // References the user who owns the information
}

```

## API Routes

Base URL: /api/v1


All routes require authentication unless otherwise stated.  
JWT is passed via `Authorization: Bearer <token>`.

---

### Authentication

POST `/auth/login`
- Authenticate user and return JWT
- Blocks inactive users

GET `/auth/me`
- Return the currently authenticated user

---

### Users (Soft Delete)

GET `/users`
- Get list of active users
- Permissions: manager, admin, owner

GET `/users/{user_id}`
- Get a specific user profile
- Permissions: authenticated users

PATCH `/users/me/title`
- Update current user’s job title
- Permissions: self

PATCH `/users/{user_id}/role`
- Update a user’s role
- Permissions: admin, owner

PATCH `/users/{user_id}/deactivate`
- Soft delete user (`is_active = false`)
- Permissions: admin, owner

---

### Branches

GET `/branches`
- Get all branches
- Permissions: authenticated users

GET `/branches/{branch_id}`
- Get branch details
- Permissions: authenticated users

---

### Teams (Soft Delete)

POST `/teams`
- Create a new team
- Permissions: manager, admin, owner

GET `/teams`
- Get active teams
- Permissions: authenticated users

GET `/teams/{team_id}`
- Get team details and members
- Permissions: authenticated users

POST `/teams/{team_id}/members`
- Add a user to a team
- Permissions: manager, admin, owner

PATCH `/teams/{team_id}/members/{user_id}`
- Remove a user from a team
- Permissions: manager, admin, owner

PATCH `/teams/{team_id}/deactivate`
- Soft delete team
- Permissions:
  - Team creator (manager+)
  - Admin
  - Owner

---

### Groups (Soft Delete)

POST `/groups`
- Create a group
- Permissions: manager, admin, owner

GET `/groups`
- Get active groups
- Permissions: authenticated users

GET `/groups/{group_id}`
- Get group details
- Permissions: authenticated users

POST `/groups/{group_id}/join`
- Join a group
- Permissions: authenticated users

PATCH `/groups/{group_id}/leave`
- Leave a group
- Permissions: authenticated users

PATCH `/groups/{group_id}/deactivate`
- Soft delete group
- Permissions:
  - Group creator (manager+)
  - Admin
  - Owner

---

### Posts (Soft Delete)

GET `/posts`
- Get main feed posts
- Supports filtering by `type_of_post`
- Excludes soft-deleted posts
- Permissions: authenticated users

POST `/posts`
- Create a post
- Permissions: authenticated users

GET `/groups/{group_id}/posts`
- Get posts for a specific group
- Permissions: authenticated users

PATCH `/posts/{post_id}/deactivate`
- Soft delete post (`is_deleted = true`)
- Permissions:
  - Post owner
  - Admin

---

### Post Images

POST `/posts/{post_id}/images`
- Upload images to post (AWS S3)
- Permissions: post owner

PATCH `/post-images/{image_id}/deactivate`
- Soft delete post image
- Permissions: post owner

---

### Comments (Hard Delete)

POST `/posts/{post_id}/comments`
- Create a comment
- Permissions: authenticated users

DELETE `/comments/{comment_id}`
- Permanently delete a comment
- Permissions:
  - Comment owner
  - Admin

---

### Reactions (Hard Delete)

POST `/posts/{post_id}/reactions`
- Add or update reaction
- One reaction per user per post
- Permissions: authenticated users

DELETE `/posts/{post_id}/reactions`
- Permanently remove current user’s reaction
- Permissions: authenticated users

---

### Announcements (Soft Delete)

GET `/announcements`
- Get active announcements
- Permissions: authenticated users

POST `/announcements`
- Create company-wide announcement
- Permissions: admin, owner

PATCH `/announcements/{announcement_id}`
- Update announcement
- Permissions: admin, owner

PATCH `/announcements/{announcement_id}/deactivate`
- Soft delete announcement
- Permissions: admin, owner

---

### Events (Soft Delete)

GET `/events`
- Get active events
- Permissions: authenticated users

POST `/events`
- Create an event
- Permissions: manager, admin, owner

GET `/events/{event_id}`
- Get event details
- Permissions: authenticated users

POST `/events/{event_id}/rsvp`
- RSVP to an event
- Permissions: authenticated users

PATCH `/events/{event_id}/deactivate`
- Soft delete event
- Permissions:
  - Event creator (manager+)
  - Admin
  - Owner

---

### Media (AWS S3)

POST `/media/upload`
- Generate signed S3 upload URL
- Permissions: authenticated users

GET `/media/{media_id}`
- Retrieve media metadata
- Permissions: authenticated users



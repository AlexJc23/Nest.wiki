## Features

### Authentication & Access
- JWT-based authentication
- Role-based access control (RBAC)
- User account deactivation for terminated employees
- Inactive users are prevented from logging in
- Soft-delete strategy for preserving historical data

### User Profiles
- Viewable employee profiles
- Editable job title (self-managed)
- Read-only role display
- Profile photo uploads (AWS S3)
- Google Chat deep link for direct messaging
- Branch and team visibility

### Main Social Feed
- Company-wide social feed
- All users can create posts
- Text and image-based posts
- Post categories:
  - General
  - Digital Tech Updates
- Soft-deleted posts for moderation
- Chronological feed ordering

### Comments & Reactions
- Commenting on posts
- Soft-delete comments
- Post reactions (likes, acknowledgements, etc.)
- One reaction per user per post

### Announcements
- Company-wide announcements
- Admin and higher-level roles only can create announcements
- Visible to all users
- Priority levels (low, normal, high)
- Active/inactive announcement control

### Teams
- Team creation by managers and admins
- Optional branch association for teams
- Add and remove team members
- Team membership displayed on user profiles

### Groups
- Group creation by managers and admins
- Branch-based or cross-branch groups
- Join and leave group functionality
- Group-specific feed with posts and interactions

### Events
- Event creation by managers and admins
- Company-wide or branch-specific events
- Event RSVP system (going, maybe, declined)
- Event attendance tracking

### Media Storage
- Image uploads for profiles and posts
- AWS S3 for media storage
- Support for multiple images per post
- Ordered image display

### Administration
- User role management (admin-only)
- User deactivation and access control
- Team and group oversight
- Announcement management
- Content moderation tools

### Mobile Application
- Built with React Native
- Mobile-first design
- Tab-based navigation
- Work-focused user experience

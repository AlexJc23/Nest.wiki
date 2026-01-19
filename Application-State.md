## Application State Architecture

The application state is managed using Redux Toolkit with feature-based slices.  
Each slice represents a domain of the application and maps closely to backend API resources.

This architecture is optimized for a mobile-first React Native application.

---

### Authentication State (authSlice)
**Purpose:** Handle authentication state and current user data.

**State:**
- user
- token
- isAuthenticated
- loading
- error

**Responsibilities:**
- Login and logout
- Store JWT token
- Fetch current user (`/auth/me`)
- Block access for inactive users

---

### Users State (usersSlice)
**Purpose:** Manage user data and profiles.

**State:**
- users
- selectedUser
- loading
- error

**Responsibilities:**
- Fetch user list (manager+)
- Fetch individual user profiles
- Update user title (self)
- Update user role (admin+)
- Deactivate user accounts (admin+)

---

### Branches State (branchesSlice)
**Purpose:** Store branch-related data.

**State:**
- branches
- selectedBranch
- loading
- error

**Responsibilities:**
- Fetch all branches
- Fetch branch details
- Support branch-based filtering

---

### Posts State (postsSlice)
**Purpose:** Manage the main feed and group posts.

**State:**
- posts
- loading
- error
- filters

**Responsibilities:**
- Fetch main feed posts
- Create posts
- Soft delete posts
- Filter posts by type (general, digital tech updates)
- Attach images to posts

---

### Comments State (commentsSlice)
**Purpose:** Manage post comments.

**State:**
- commentsByPost
- loading
- error

**Responsibilities:**
- Fetch comments for a post
- Create comments
- Hard delete comments

---

### Reactions State (reactionsSlice)
**Purpose:** Manage reactions on posts.

**State:**
- reactionsByPost
- loading
- error

**Responsibilities:**
- Add or update reactions
- Remove reactions
- Enforce one reaction per user per post

---

### Announcements State (announcementsSlice)
**Purpose:** Manage company-wide announcements.

**State:**
- announcements
- loading
- error

**Responsibilities:**
- Fetch active announcements
- Create announcements (admin+)
- Update announcements
- Soft delete announcements

---

### Teams State (teamsSlice)
**Purpose:** Manage teams and team membership.

**State:**
- teams
- selectedTeam
- loading
- error

**Responsibilities:**
- Fetch teams
- Create teams (manager+)
- Add team members
- Remove team members
- Soft delete teams

---

### Groups State (groupsSlice)
**Purpose:** Manage groups and group membership.

**State:**
- groups
- selectedGroup
- loading
- error

**Responsibilities:**
- Fetch groups
- Create groups (manager+)
- Join groups
- Leave groups
- Soft delete groups
- Fetch group-specific posts

---

### Events State (eventsSlice)
**Purpose:** Manage events and RSVPs.

**State:**
- events
- selectedEvent
- loading
- error

**Responsibilities:**
- Fetch events
- Create events (manager+)
- RSVP to events
- Soft delete events

---

### Media State (mediaSlice)
**Purpose:** Handle media uploads and metadata.

**State:**
- uploads
- loading
- error

**Responsibilities:**
- Request signed AWS S3 upload URLs
- Track upload progress
- Attach uploaded media to posts or profiles

---

### UI State (uiSlice)
**Purpose:** Manage UI-only state.

**State:**
- globalLoading
- errors
- modals
- toasts

**Responsibilities:**
- Global loading indicators
- Error handling
- Modal visibility
- Toast notifications

---

## Application State Summary

- Feature-based slice organization
- Backend-aligned state structure
- Mobile-optimized data flow
- Minimal duplication of server state
- Clear separation of concerns

---

## Naming Convention

- Feature slices implemented with Redux Toolkit
- Async logic handled via `createAsyncThunk`
- API calls isolated in service files
- UI-only state kept separate from server state

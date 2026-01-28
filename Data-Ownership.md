# Data Ownership

This document defines ownership and responsibility rules for core data entities within Nest.

These rules guide authorization, moderation, and deletion behavior.

---

## Ownership Rules

- Groups own all posts, events, and announcements created within them.
- Users are considered the creators of their own posts.
- Admins may moderate or remove any group-owned content.
- Members may only modify content they personally created (if allowed).

---

## Deletion Behavior

- Deleting a group removes all associated posts, events, announcements, and memberships.
- Deleting a user removes or anonymizes their authored content, depending on implementation.
- Admin actions supersede individual ownership when moderation is required.

---

## Authorization Implications

- Ownership does not override role-based permissions.
- All destructive actions must be validated against both role and ownership.
- Backend authorization is the source of truth.

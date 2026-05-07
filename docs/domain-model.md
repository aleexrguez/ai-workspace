# AI Workspace — Domain Model (v1)

## Entities

### User

| Field    | Type   | Constraints       |
|----------|--------|-------------------|
| id       | string | PK                |
| clerkId  | string | unique            |
| email    | string |                   |
| name     | string |                   |
| createdAt| datetime |                 |

Synced from Clerk via webhooks.

### Workspace

| Field    | Type   | Constraints       |
|----------|--------|-------------------|
| id       | string | PK                |
| name     | string |                   |
| slug     | string | unique            |
| createdAt| datetime |                 |

### Membership

| Field       | Type   | Constraints                        |
|-------------|--------|------------------------------------|
| id          | string | PK                                 |
| userId      | string | FK → User                          |
| workspaceId | string | FK → Workspace                     |
| role        | enum   | owner, admin, member, viewer       |
| createdAt   | datetime |                                  |

Unique constraint on `(userId, workspaceId)`.

### Document

| Field        | Type   | Constraints                            |
|--------------|--------|----------------------------------------|
| id           | string | PK                                     |
| workspaceId  | string | FK → Workspace                         |
| uploadedById | string | FK → User                              |
| name         | string |                                        |
| mimeType     | string |                                        |
| status       | enum   | pending, processing, ready, error      |
| storageKey   | string |                                        |
| createdAt    | datetime |                                      |

### Conversation

| Field       | Type   | Constraints        |
|-------------|--------|--------------------|
| id          | string | PK                 |
| workspaceId | string | FK → Workspace     |
| createdById | string | FK → User          |
| title       | string |                    |
| createdAt   | datetime |                  |

### Message

| Field          | Type   | Constraints                    |
|----------------|--------|--------------------------------|
| id             | string | PK                             |
| conversationId | string | FK → Conversation              |
| role           | enum   | user, assistant, system        |
| content        | string |                                |
| citations      | json   | nullable                       |
| createdAt      | datetime |                              |

### Job

| Field       | Type     | Constraints                             |
|-------------|----------|-----------------------------------------|
| id          | string   | PK                                      |
| workspaceId | string   | FK → Workspace                          |
| documentId  | string   | FK → Document, nullable                 |
| type        | string   |                                         |
| status      | enum     | pending, running, completed, failed     |
| error       | string   | nullable                                |
| startedAt   | datetime | nullable                                |
| completedAt | datetime | nullable                                |
| createdAt   | datetime |                                         |

### AuditLog

| Field        | Type   | Constraints        |
|--------------|--------|--------------------|
| id           | string | PK                 |
| workspaceId  | string | FK → Workspace     |
| userId       | string | FK → User          |
| action       | string |                    |
| resourceType | string |                    |
| resourceId   | string |                    |
| metadata     | json   |                    |
| createdAt    | datetime |                  |

### UsageEvent

| Field        | Type     | Constraints        |
|--------------|----------|--------------------|
| id           | string   | PK                 |
| workspaceId  | string   | FK → Workspace     |
| userId       | string   | FK → User          |
| action       | string   |                    |
| model        | string   | nullable           |
| inputTokens  | int      | nullable           |
| outputTokens | int      | nullable           |
| costCents    | int      | nullable           |
| createdAt    | datetime |                    |

## Relationships

```
User 1──* Membership *──1 Workspace
Workspace 1──* Document
Workspace 1──* Conversation
Workspace 1──* Job
Workspace 1──* AuditLog
Workspace 1──* UsageEvent
Conversation 1──* Message
Document 1──* Job
User 1──* Document (uploadedBy)
User 1──* Conversation (createdBy)
User 1──* AuditLog
User 1──* UsageEvent
```

## Key Constraints

- `workspaceId` is present on every tenant-scoped entity (Document, Conversation, Job, AuditLog, UsageEvent).
- No entity is accessible without workspace membership validation in the service layer.
- User records are created and synced from Clerk via webhooks using `clerkId`.
- The Membership `(userId, workspaceId)` pair is unique — a user can have only one role per workspace.

## Notes

This is a logical model for v1. The Prisma schema will be the source of truth once created. v2/v3 will extend this model (e.g., Chunk entity for RAG vectors, ToolCall for agent actions).

# Data And Storage

Version 1 stores data under account-aware localStorage keys:

```text
routineTracker.users
routineTracker.session
routineTracker.habitsByUser
routineTracker.completionsByUser
```

Date keys use local calendar format:

```text
YYYY-MM-DD
```

Important storage limitation: data exists only in the same browser, device, and site origin. Clearing browser site storage removes local accounts, habits, and history.

## Data Model

User:

```text
id
name
email
passwordMarker or mockPasswordHash
createdAt
```

Session:

```text
currentUserId
signedInAt
```

Habit:

```text
id
title
description
detailsEnabled
detailsRequired
detailMode: single | multiple
detailOptions[]
allowCustomDetail
progressEnabled
isActive
createdAt
updatedAt
```

Detail option:

```text
id
label
isActive
createdAt
```

Completion:

```text
completed
details[]
note
completedAt
```

Completion detail:

```text
optionId
labelSnapshot
```

The checkbox is the source of completion. Details and progression notes are optional metadata unless a future habit setting explicitly makes details required.

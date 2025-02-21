# Web API Endpoint structure

This page lists most significant API endpoints for LarpakeServer web API. Note that data might not be kept up-to-date all the time, so please check correct object signatures and endpoint paths from `openapi` -page or from the code.

### About events 

_This was before name change_

- Larpake~Event~Task means task that gains Lärpäke points.
- OrganizationEvent means event that might not give you Lärpäke points and is same as event in Luuppi.fi website. This is more specific place and time event than LarpakeEvent

### About notation

Here are small tips on notation in this document

- `?` (question mark) is used to tell value can be set to NULL
- `{ }` (curly brackets containing text) object with property names and types
- `Guid` or `UUID` mean the same type of value, see more on internet
- 'Query' means request url query string 
- 'Body' means request body
- 'Returns' means api response body

## Endpoints needed for development

Here are listed some endpoints that are used for development 
purposes only and are changed later. 

### `/api/authentication/sign-up`

```
Create new user in database.

Method: POST

Body: { StartYear int? }

Returns: { Id Guid }
```

### `/api/authentication/login`

```txt
Create access and refresh tokens for user.

Method: POST

Body: { UserId Guid }

Returns: { AccessToken, RefreshToken, RefreshTokenExpiresAt DateTime }
```

## Non-admin client endpoints

Note that some request query/body values might not be included here, 
because they are not necessary.

### `/api/larpakkeet/own`

```txt
Get all larpakkeet user is currently attending 
(user is in freshman group that points into larpake). 
Larpake sections are also returned.

Method: GET

Query: { minimize bool? } 

Notes: 
- minimize=true can be used to hide larpake sections from query, only larpake object is retrieved
```

### `/api/larpake-tasks`

```
Get larpake tasks.

Method: GET

Query: { GroupId long?, SectionId long?, LarpakeId long?, IsCancelled bool? }

Notes:
- You can filter by any query value, but most of the time only one is needed
- IsCancelled filters tasks that are cancelled (soft deleted)
```

### `/api/larpake-tasks/{taskId}/attendance-opportunies`

```
Get organization event id associated with specific larpake event.

Method: GET
```

### `/api/org-events/`

```
Get organization events.

Method: GET

Query: { Before DateTime?, After DateTime? }

Notes:
- filter by before or after date
```

### `/api/org-events/{eventId}`

```
Get specific organization event.

Method: GET

Path: { eventId long }
```

### `/api/attendances`

```
Get (own) attendances. 

Method: GET

Query: { Before DateTime?, After DateTime?, CompletedBefore DateTime?, 
CompletedAfter DateTime?, LarpakeTaskId long?, IsCompleted bool? }

Notes:
- Can filter by completion, time or both
- If no admin permissions, user can only access own attendances
```

### `/api/attendances/{taskId}`

```
Get attendance key for qr-code generation.

Method: POST

Path: { taskId long }
```

### `/api/users/{userId}/reduced`

```
Get public user infomation like username

Method GET
```

### `/api/groups/own`

```
Get freshman groups user is currently attending. 

Method: POST

Query: { StartYear int? LarpakeId long?, DoMinimize bool }

Notes: 
- Filter by year, larpake id
- DoMinimize hides group members
```

### `/api/signatures/{signatureId}`

```
Get tutor signature by id.

Method: POST

Path: { signatureId Guid }
```

### `/api/sse/subscribe`

```
Subscribe to completed event attendance updates send by server. 
Uses SSE (Server Sent Events) technology.

Method: GET
```

### `/api/openapi`

```
See up-to-date api signature (endpoints and data objects).

Method: GET
```
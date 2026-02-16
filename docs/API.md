# API Reference

## Endpoints (TBD)

### Tasks

#### Create Task
```
POST /api/tasks
Body: { name, description, schedule, codexAction }
```

#### List Tasks
```
GET /api/tasks
```

#### Update Task
```
PUT /api/tasks/:id
Body: { name, description, schedule, status }
```

#### Delete Task
```
DELETE /api/tasks/:id
```

### Execution

#### Trigger Task
```
POST /api/tasks/:id/execute
```

#### Get Task Status
```
GET /api/tasks/:id/status
```

## Response Format

```json
{
  "success": true,
  "data": {},
  "message": "Operation successful",
  "timestamp": "2026-02-16T00:00:00Z"
}
```

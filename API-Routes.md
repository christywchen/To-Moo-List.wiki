## /lists
A logged in user can create, edit, or delete a list.
```
  GET /api/lists/
  GET /api/:listId/tasks
  POST /api/lists/
  PATCH /api/lists/:listId
  DELETE /api/lists/:listId
```

## /tasks
A logged in user can create, edit, or delete a task. Tasks can also be searched.
```
  GET /api/tasks/
  GET /api/tasks/:word(*+)
  GET /api/tasks/:taskId
  GET /api/tasks/completed
  GET /api/tasks/today
  GET /api/tasks/tomorrow
  POST /api/tasks/
  PATCH /api/tasks/:taskId
  DELETE /api/tasks/:taskId
```

## /priorities
A logged in user can get tasks by priority.
```
  GET /api/priorities/
  GET /api/priorities/:priorityId
  POST /api/priorities/
```

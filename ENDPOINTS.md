**Task Management Endpoints (7 endpoints)**

* GET /tasks - List all tasks with filtering
* POST /tasks - Create new task
* GET /tasks/{task_id} - Get specific task
* PUT /tasks/{task_id} - Update task
* DELETE /tasks/{task_id} - Delete task
* PATCH /tasks/{task_id}/complete - Mark as complete
* POST /tasks/{task_id}/tags - Add tags to task
* DELETE /tasks/{task_id}/tags/{tag_id} - Remove tag from task

**Tag Endpoints (4 endpoints)**

* GET /tags - List all tags with statistics
* GET /tags/{tag_id} - Get tag details
* GET /tags/name/{tag_name} - Get tag by name
* GET /tags/{tag_id}/tasks - Get tasks by tag

**Calendar Sync Endpoints (4 endpoints)**

* POST /calendar/sync - Manual full sync
* POST /calendar/sync/{task_id} - Sync specific task
* GET /calendar/conflicts - List conflicts
* POST /calendar/conflicts/{conflict_id}/resolve - Resolve conflict

**Statistics Endpoint**

* GET /statistics/overview - Overall system stats
## /
This is where the home page is displayed. When a user is not logged in, they will see a splash page with various navigation links. Logged in users will get redirected to /dashboard.

```
  GET /
```

## /login 
This page displays a login form. Logged in users will get redirected to /dashboard.
```
  GET /login
  POST /login
```
## /signup
This page displays a signup form. Logged in users will get redirected to /dashboard.
```
  GET /signup
  POST /signup
```
## /dashboard 
This page will redirect the user to /dashboard/today and display all the tasks and lists created for/by the user. This webpage also has a form where the logged-in user can create, review, update, and delete tasks, as well as a navigation bar with login/signup or logout buttons. 

Because the dashboard updates and CRUD operations are dynamic, these url paths are meant primarily for allowing the user to see what information is being displayed to them as well as allowing the app to extract information that aids in fetch calls. Other than /dashboard, they cannot be used to directly access the content.
```
  GET /dashboard
  GET /dashboard/#today
  GET /dashboard/#tomorrow
  GET /dashboard/#all
  GET /dashboard/#completed
```
## /dashboard/#lists
This page is mainly the same as the dashboard, but only displays the tasks that are specific to a list id. 

Because the dashboard updates and CRUD operations are dynamic, these url paths are meant primarily for allowing the user to see what information is being displayed to them as well as allowing the app to extract information that aids in fetch calls. They cannot be used to directly access the content and users must instead navigate to lists by going to /dashboard first.
```
  GET /dashboard/#lists/:listId
  GET /dashboard/#lists/:listId/tasks/:taskId
```
## /dashboard/#priority
This page is mainly the same as the dashboard, but only displays the tasks that are specific to a priority id. 

Because the dashboard updates and CRUD operations are dynamic, these url paths are meant primarily for allowing the user to see what information is being displayed to them as well as allowing the app to extract information that aids in fetch calls. They cannot be used to directly access the content and users must instead navigate to lists by going to /dashboard first.
```
  GET /dashboard/#priority/:priorityId
  GET /dashboard/#priority/:priorityId/tasks/:taskId
```
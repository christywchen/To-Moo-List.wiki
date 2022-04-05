## Account Login and Sign Up
* **Signup**: As an unregistered/unauthorized user, I want to be able to sign up for an account from the site homepage.
  * On the /signup page:
    * I would like to enter my email, username, first name, last name, password to sign up.
    * I would like to automatically get logged in after sign up and be redirected to the task lists /dashboard.
      * So I can seamlessly access the site’s functionality.
  * If I enter invalid sign up info:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So I can try again without needing to refill form data.

* **Account Log In**: As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
      * I would like to be able to enter username/email and password to log in.
      * I would like to be logged in automatically upon successful completion of the login form and be redirected to the task lists dashboard.
        * So that I can seamlessly access the site's functionality.
    * When I enter invalid data on the login form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

* **Account Log Out**: As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I would like to be able to log out of my account and be redirected to a splash page.
        * So that I can easily log out to keep my information secure.

* **Authenticated Users**: If I am already authenticated and logged in, if I navigate to the root of the site, I will automatically get redirected to /dashboard/#today.
  * If I am not authenticated already, I will be redirected to a page that asks me to log in or sign up.

## Lists
* **Creating Lists**: As a logged in user I want to be able to create lists by clicking a button in the sidebar. Clicking the button will prompt me to create a list. I can also hover an individual list link and be able to go into that list and see its tasks or be able to rename or delete that list.
  * While on /dashboard page:
    * I can create a list and name the list.
      * So later on, I can create tasks that go into the list.
* **Viewing Lists**: I want to be able to see individual list pages by navigating from the sidebar.
  * While on /dashboard/#lists/:listId page:
    * I will be able to see all of the tasks within the selected list.
      * So I can easily see all tasks within a certain list.
    * I will be able to see the due date of each task.
    * If a task is overdue, I want there to be a special denotation.
      * So I can easily know when tasks are due and how to prioritize completing them.
* **Editing Lists**: As a logged in user I want to be able to edit lists by changing the list name.
  * When I’m anywhere in the dashboard:
    * I can edit the list name.
      * So I can reorganize my lists and/or fix any typos that may occur on initial creation.
* **Deleting Lists**: As a logged in user I want to be able to delete lists.
  * When I’m anywhere in the dashboard:
    * I can delete a list.
      * So I can avoid cluttering my dashboard with unwanted lists.

## Tasks
* **Creating Tasks**: As a logged in user, I want to be able to create tasks within a created list. After adding a task I would like to see my task populate without reloading the page.
  * When I’m on a /dashboard/#lists/:listId page:
    * I can tag tasks with a category label.
      * So I can organize tasks by similar categories.
    * I can assign tasks to lists.
      * So I can organize similar tasks within the same location.
      * If I’m already on the /dashboard/list/:id page, the task will automatically be assigned to the current list.
    * If I don’t assign a task to a list, it will be assigned to a default list.
    * I can mark tasks as complete.
      * I will see a checkmark appear next to completed tasks.
        * So I can know whether or not a task has been completed.
* **Viewing Tasks**: As a logged in user, I want to be able to view my tasks. On login, I want to be able to see the “today’s tasks” list with all of its tasks by default. After clicking a list, I want to be able to see all of the tasks within that list. I would like to have an option to see “all tasks.”
  * On login, while on the /dashboard page:
    * I want to see all tasks within “today’s tasks” by default
      * So I know what tasks are due today
  * If I’m on a /dashboard/#lists/:listId page:
    * I want to see all tasks associated with that list.
    * If I select “all tasks” I would like to be able to see all tasks in all lists.
      * So I can view only tasks based on what list they’re in.
* **Updating Tasks**: As a logged in user, I want to be able to update my tasks, including changing the name, due date, and list it’s in, all without having to refresh the page.
  * While on a /dashboard/#lists/:listId page:
    * I can change the name of a task.
    * I can change the due date of a task.
    * I can move the task into a different list.
      * So I can fix any errors I make in my tasks or lists.
    * I can also click on an individual task to get more details about that task as well as edit other details about it.
* **Deleting Tasks**: As a logged in user, I want to be able to delete my tasks.
  * While on a /dashboard/list/:id page:
    * I can click a "Delete" button next to a task and it will immediately get removed from the list without any page reloading.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Task Details Summary
* **Viewing and Editing a Task**: As a logged in user, I want to be able to view and edit the details of a task.
  * While I’m on a /dashboard/#lists/:listId/tasks/:taskId page:
    * I would like to see a taskbar appear along with a summary of the tasks.
      * So I can view the summary of a given task while still being able to view all the other tasks on the task list.
    * In the task summary, I can further edit the task by changing its name, deadline, priority tag, and description.
      * So that I can make revisions to an individual task.
    * The dashboard sidebar will still show me my other lists.
      * So I can easily navigate through the dashboard to where I want to go.

## Task Status
* **Viewing Overall Task Status**: As a logged in user, I want to be able to view where I stand with my tasks overall.
  * While I’m anywhere on the site and the task details panel isn't showing:
    * I would like to see separate counters for:
      * The amount of pending tasks in the list.
      * How many tasks are due today.
      * How many tasks are completed.
    * So I can get a quick overview of the number of tasks and which ones are due when.
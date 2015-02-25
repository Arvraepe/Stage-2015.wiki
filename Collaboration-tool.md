# Collaboration tool specification

## Purpose of the tool
A quick and easy way to define projects (might be it-unrelated) and add tasks to them. Assign tasks to collaborators and finish boards (and projects)

## Project properties
* **id**: UUID http://en.wikipedia.org/wiki/Universally_unique_identifier
* **name**: Unique name of the project
* **boards**: List of boards that are attached to project
* **manager**: User that manages the project (administrator)
* **collaborators**: List of users that can be assigned to tasks in this project
* **deadline**: Deadline of the project

## Board properties
* **id**: UUID
* **name**: Unique name of the board (unique in project)
* **tasks**: List of tasks in the board
* **deadline**: The deadline for the board
* **task_states**: Dynamic list (changeable) or fixed (Todo, In progress, Done) 

## Task properties
* **id**: UUID
* **name**: Task title
* **description**: More information about the task
* **assignee**: Person that is assigned to the task
* **creator**: Creator of the task
* **state**: State of the task (needs to be a valid state in the parent board's task_states list)

## User properties
* **id**: UUID
* **name**: unique username
* **email**: email adress (for notification use)
* **password**: secured password (should be hashed and salted)

## Notification properties
* **id**: UUID
* **title**: Title of the notification
* **type**: Type of notification (TASK, BOARD, PROJECT, USER, ... etc)
* **reference**: The id of the task, board...
* **message**: the auto generated message
* **receiver**: User that will receive the message
* **read**: indicates if the receiver has read the notification  
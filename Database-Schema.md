# Database Schema

## `Users`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| firstName  | string | not null |
| lastName  | string  | not null |
| username  | string | unique, not null |
| password  | string | not null |
| email  | email | unique, not null |

## `Lists`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | string  | not null |
| userId  | integer  | not null |
* `userId` references `Users` table

## `Priorities`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | string  | unique, not null |

## `Tasks`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | string  | not null |
| description  | text  | |
| deadline  | date  | |
| isComplete  | boolean  | not null |
| priorityId  | integer  | foreign key, not null |
| listId  | integer  | foreign key, not null |
| userId  | integer  | foreign key, not null |
* `priorityId` references `Priorities` table
* `listId` references `Lists` table
* `userId` references `Users` table
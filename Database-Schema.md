# Database Schema

## users

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
username  | string  | not null, unique |
hashedPassword  | string  | not null, hashedPassword  |
email  | string  | not null, unique, email  |

## events

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
eventName  | string  | not null, unique |
eventDescription  | string  | not null  |
eventCreator  | string  | (optional?)  |

## rsvp ?? not sure if i need yet

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
listId  | integer  | not null, foreign key, references lists.id  |
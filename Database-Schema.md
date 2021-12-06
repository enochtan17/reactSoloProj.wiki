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
name  | string  | not null, unique |
location  | string  | not null |
details  | string  | not null  |
date  | string  | not null |
host  | string  | not null  |
attendees | string | ?not sure about where to put this one yet. |

## rsvp ?? not sure if i need yet

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
listId  | integer  | not null, foreign key, references lists.id  |
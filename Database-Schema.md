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
hostId  | integer  | not null, foreign key, references users.id |
name  | string  | not null, unique |
location  | string  | not null |
details  | string  | not null  |
date  | string  | not null |
time | string | not null |

## rsvps

column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
eventId  | integer  | not null, foreign key, references events.id |
userId  | integer  | not null, foreign key, references users.id |
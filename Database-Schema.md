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
time | string | not null |
host  | string  | not null, unique |

## rsvpLists

column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
eventId  | integer  | not null, references event.id |
attendees | string | |
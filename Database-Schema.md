# Database Schema

## users

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
username  | string  | not null, unique, username of user |
hashedPassword  | string  | not null, hashedPassword  |
email  | string  | not null, unique, email  |

## events

## rsvp
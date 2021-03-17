users:

| column_name | data_type | details |
| --- | --- | --- |
|id  |  integer  |  not null, primary key |
|username  |  string  |  not null, indexed, unique|
|password_digest  |  string  |  not null |
|session_token  |  string  |  not null, indexed, unique |
|email  |  string  |  not null, indexed, unique|
|created_at  |  datetime  |  not null |
|updated_at  |  datetime  |  not null |

* user has_many routes
* user has_many workouts
* user has_many friends

routes:

| column_name | data_type | details |
| --- | --- | --- |
|id  |  integer  |  not null, primary key |
|user_id  |  integer  |  not null,    foreign key |
|route_name  |  string  |  not null, indexed, unique|
|route_start_location  |  point/float  |  not null |
|route_end_location  |  point/float  |  not null |
|route_distance  |  float  |  not null |
|created_at  |  datetime  |  not null |
|updated_at  |  datetime  |  not null |

* route belongs_to creator
* route has_many workouts
* route has_many athletes

workout:

| column_name | data_type | details |
| --- | --- | --- |
|id  |  integer  |  not null, primary key |
|user_id  |  integer  |  not null,    foreign key |
|route_id |  integer  |  not null,    foreign key |
|workout_type  |  string  |  not null  |
|workout_start_time  |  timestamp  |  not null |
|workout_end_time  |  timestamp  |  not null |
|created_at  |  datetime  |  not null |
|updated_at  |  datetime  |  not null |

* workout belongs_to athlete
* workout belongs_to route

friends: 

| column_name | data_type | details |
| --- | --- | --- |
|id  |  integer  |  not null, primary key |
|user_id  |  integer  |  not null,    foreign key |
|friend_id  |  integer  |  not null,    foreign key |
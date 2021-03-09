users:

---------------------------------------------------------------
|id  |  integer  |  not null  |  primary key                  |
---------------------------------------------------------------
|username  |  string  |  not null  |  indexed  |  unique      |
---------------------------------------------------------------
|password_digest  |  string  |  not null                      |
---------------------------------------------------------------
|session_token  |  string  |  not null  |  indexed  |  unique |
---------------------------------------------------------------
|email  |  string  |  not null  |  indexed  |  unique         |
---------------------------------------------------------------
|created_at  |  datetime  |  not null                         |
---------------------------------------------------------------
|updated_at  |  datetime  |  not null                         |
---------------------------------------------------------------

routes:
----------------------------------------------------------
id    integer    not null,    primary key
user_id    integer    not null,    foreign key
route_start_location    point/float    not null
route_end_location    point/float    not null
route_mileage    float    not null
----------------------------------------------------------

workout:
----------------------------------------------------------
id    integer    not null,    primary key
user_id    integer    not null,    foreign key
route_start_location    point/float    not null
route_end_location    point/float    not null
route_mileage    float    not null
workout_start_time    timestamp    not null
workout_end_time    timestamp    not null

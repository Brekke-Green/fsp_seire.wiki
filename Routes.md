## Backend Routes

### Static Page

* `GET /` - StaticPagesController#root

### Session 

* `POST /api/session` - logs in user
* `DELETE /api/session` -  logs out user

### Athletes

* `GET /api/users/:id` - returns user information of matching id
* `POST /api/users` - new user creation (sign up)
* `GET /api/users/:id/users` - returns all user friend information for one specific user

### Routes

* `GET /api/users/:id/routes` - returns all route information from routes created by one specific user
* `GET /api/routes/:id` - returns specific route information
* `POST /api/routes` - creates a new route
* `PUT /api/routes/:id` - updates a specific route
* `DELETE /api/routes/:id` - deletes a specific route

### Workouts

* `GET /api/users/:id/workouts` - returns all route information from workouts created by one specific user
* `GET /api/workouts/:id`  - returns specific workout information
* `POST /api/workout` - creates a new workout
* `PUT /api/workouts/:id` - updates a specific workout
* `DELETE /api/workouts/:id` - deletes a specific workout

***


## Frontend Routes

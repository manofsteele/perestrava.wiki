# Backend Routes

## `HTML`

* `GET /StaticPagesController/root`

# API Endpoints

## `users`

* `GET /api/users/:user_id` -- gets user's profile page, with feed and stats 

* `POST /api/users` -- create new user

## `session`

* `POST /api/session` -- create new session 

* `DELETE /api/session` -- logout

## `routes`

* `GET /api/routes` -- gets user's routes 

* `GET /api/route/:route_id` -- gets a single route 

* `POST /api/routes` -- create new route 

* `DELETE /api/routes/:route_id` -- delete route 

## `workouts`

* `GET /api/workouts` -- gets user's workouts 

* `POST /api/workouts` -- create new workout 

* `GET /api/workout/:workout_id` -- gets a single workout 

* `PATCH /api/workout/:workout_id` -- edit a workout

* `DELETE /api/workouts/:workout_id` -- delete workout 
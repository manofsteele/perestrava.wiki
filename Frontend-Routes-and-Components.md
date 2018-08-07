# Frontend Routes and Components

## Frontend routes

### Component Hierarchy 

* `Root`

  * `App`

  * `MainPage`  -- all components below go in here

  * `Navbar`

  * `Footer`


### Routes, with subsidiary components

* `/`
  * `Splash` -- splash page 
* `/login` -- Existing user sign-in page
  * `SessionFormContainer`
    * `SessionForm` 
* `/signup` -- New user signup page
  * `SessionFormContainer`
    * `SessionForm` 
* `/users:userId` -- A user's profile page, with feed and stats
  * `FeedContainer` 
    * `FeedItem`
  * `StatsContainer`
    * `Stats`
* `/workouts` - show all a user's workouts
  * `WorkoutIndexContainer`
    * `WorkoutIndexItem`
* `/workouts/new` -- create a new workout
  * `WorkoutFormContainer`
    * `WorkoutForm`
* `/workouts/:workoutId` -- show single workout info 
  * `WorkoutContainer`
    * `Workout`
* `routes` -- show all routes
  * `RouteIndexContainer`
    * `RouteIndexItem`
* `routes/new` -- create new route
  * `NewRouteContainer`
    * `NewRouteCreator`
* `routes/:routeId` -- show single route info
  * `RouteContainer`
    * `Route`




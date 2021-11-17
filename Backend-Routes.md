###### [back to Home...](https://github.com/jyl625/mocdoc/wiki)

# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

`users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns a user

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`providers`
* `GET /api/providers/:query` - search for providers
  * accepts search query params (name, specialty, location)
* `GET /api/providers/:id` - returns a provider with the provider's appointments, reviews, specialties, and insurances.

`appointments`
* `GET /api/users/user_id/appointment/:id` - returns user's appointments
* `GET /api/appointments/:id` - returns an appointment
* `POST /api/appointments` - make an appointment
* `PATCH /api/appointments/:id` - edit an appointment 
* `DELETE /api/appointments/:id` - cancel an appointment

`reviews`
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a review 
* `DELETE /api/reviews/:id` - delete a review

Note: `reviews` does not include a `GET` route because reviews will be rendered as part of  `api/providers/show.json.jbuilder` view.

`specialties`
* `GET /api/specialties` - returns specialties

`insurances`
* `GET /api/insurances` - returns insurances
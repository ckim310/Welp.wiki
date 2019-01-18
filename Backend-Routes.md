# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information and user's profile
+ `POST /api/users` - user sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `businesses`
+ `GET /api/businesses/:id` - returns the business information/page
+ `POST /api/businesses` - create/add new business page

### `reviews`
+ `GET /api/businesses/:business_id/reviews` - returns all reviews for a business (filtered by `data`/`params`)
+ `POST /api/businesses/:business_id/reviews/:id` - creates a review for the business
+ `PATCH /api/businesses/:business_id/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `reactions`
+ `POST /api/businesses/:business_id/reviews/:review_id/reaction` - react to a review
+ `DELETE /api/businesses/:business_id/reviews/:review_id/reaction` - delete reaction of a review

## Note:
+ `POST` & `PATCH` requests for reviews are nested under businesses because you can only create & edit a review only after you select the business you want to review. To `DELETE` reviews you don't need to find the review via business.
+ Reviews does not include a `GET` route because we will have these routes render the `api/businesses/show.json.jbuilder` view. See [Sample State](sample-state).
# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - Sign up
### `session`
* `POST /api/session` - Sign in
* `DELETE /api/session` - Sign Out
### `businesses`
* `GET /api/businesses` - return relevant businesses information upon a user search 
* `GET /api/businesses/:id` -return business show page
### `comments`
* `GET /api/businesses/:business_id/comments` - return all comments of a business (on business show page)
* `POST /api/businesses/:business_id/comments` - create a comment for a current business
* `PATCH /api/businesses/:business_id/comment/:id` - edit a comment belong to current user
* `DELETE /api/businesses/:business_id/comment/:id` - remove a comment belong to current user



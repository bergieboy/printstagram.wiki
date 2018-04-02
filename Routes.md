# Routes

## HTML
  * GET / StaticPagesController#root

## API Endpoints
### `users`
  * GET `/api/users` - returns the user information for the User Search feature
  * POST `/api/users` - sign up
### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out
### `photos`
  * `GET /api/photos` - returns relevant photos (filtered by data/params)
  * `GET /api/photos/:id` - returns photo
  * `POST /api/photos` - creates a photo
  * `PATCH /api/photos/:id` - edit a photo
  * `DELETE /api/photos/:id` - remove a photo
### `comments`
  * `POST /api/photos/:photo_id/comment` - creates a comment on a photo
  * `DELETE /api/comments/:id/` - remove a comment from a photo (photo author and comment author can remove comment)
  * Note: comments does not include a PATCH route because comments cannot be edited.
  * Note: comments does not include a GET route because we will have these routes render the api/photos/show.json.jbuilder view.

### `likes`
  * `POST /api/photos/:photo_id/likes` - like a photo
  * `DELETE /api/photos/:photo_id/likes` - unlike a photo
  * Note: likes does not include a GET route because we will have these routes render the api/photos/show.json.jbuilder view.

# Frontend Routes
  * `/login`
  * `/signup`
  * `/feed` - photo feed, homepage
  * `/users/:userId` - user profile
  * `/photos/new` - create a photo (modal)
  * `/photos/:photoId` - photo show (modal)
  * `/photos/:photoId/edit` - update a photo
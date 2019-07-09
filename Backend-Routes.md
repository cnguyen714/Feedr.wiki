# HTML
* `GET /` - `StaticPagesController#root`

# API Endpoints
## `users`
* `POST /api/users` - sign up 

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `feeds`
* `GET /api/feeds` - returns a user's feeds and corresponding sources 
* `POST /api/feeds` - creates a new owned feed
* `GET /api/feeds/:feed_id` - returns an owned feed and its corresponding sources 
* `PATCH /api/feeds/:feed_id` - edit an owned feed (e.g. add a source)
* `DELETE /api/feeds/:feed_id` - removes an owned feed

## `discover`
* `GET /api/discover/:topic` - returns relevant sources filtered by topic

## `sources`
* `GET /api/source/:source_id` - returns a source and corresponding articles 

## `articles`
* `GET /api/articles/:article_id` - returns an article

## `reads`
* `POST /api/articles/:article_id/read` - marks an article as read
* `DELETE /api/articles/:article_id/read` - marks an article as unread

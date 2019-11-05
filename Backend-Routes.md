# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `boards`
- `GET /api/boards` - return relevant boards
- `GET /api/boards/:id` - show a board
- `POST /api/boards/:id` - creates a board
- `PATCH /api/boards/:id` - updates a board
- `DELETE /api/boards/:id` - deletes a board

### `lists`
- `POST api/lists` - creates a list
- `PATCH /api/lists/:id` - updates a list
- `DELETE /api/lists/:id` - deletes a board

### `cards`
- `POST api/cards` - creates a card
- `PATCH /api/cards/:id` - updates a card
- `DELETE /api/cards/:id` - deletes a card

### `comments`
- `POST api/comments` - creates a comment
- `PATCH /api/comments/:id` - updates a comment
- `DELETE /api/comments/:id` - deletes a comment
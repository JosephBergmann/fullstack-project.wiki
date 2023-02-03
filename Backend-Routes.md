# Backend Routes
## HTML

* `GET - StaticPagesController#root`

## API Endpoints

`users`
* `POST /api/users` - Creates a new account

`Session`
* `GET /api/session` -Restores a session
* `POST /api/session` -login
* `DELETE /api/session` -logout

`Questions`
* `GET /api/questions` -returns questions filtered by params
* `GET /api/questoins/:id` -returns a single question
* `POST /api/questions` -creates a question
* `PATCH /api/questions/:id` -Edits a quesetion
* `DELETE /api/questions/:id` -Deletes a question

`Answers`
* `GET /api/answers` -returns answers filtered by params
* `GET /api/answers/:id` -returns a single answer
* `POST /api/answers` -creates an answer
* `PATCH /api/answers/:id` -Edits an answer
* `DELETE /api/answers/:id` -Deletes an answer

`Votes`
* `POST /api/votes` -submit a vote
* `DELETE /api/votes/:id` -remove a vote
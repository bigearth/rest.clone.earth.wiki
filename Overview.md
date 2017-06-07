## REST routes

### Models

* User
* Clone

### Relationships

* User has many clones
* Clones belong to users

### Routes

#### User

* `GET`	`/users` display a list of all users
* `POST` `/users` create a new user
* `GET`	`/users/:id` display a specific user
* `PATCH/PUT`	`/users/:id` update a specific user
* `DELETE` `/users/:id` delete a specific user

#### Clone

* `GET`	`/users/:id/clones` display a list of all clones for a user
* `POST` `/users/:id/clones` create a new clone for a user
* `GET`	`/users/:id/clones/:id` display a specific clone for a user
* `PATCH/PUT`	`/users/:id/clones/:id` update a specific clone for a user
* `DELETE` `/users/:id/clones/:id` delete a specific clone for a user
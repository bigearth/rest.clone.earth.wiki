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
  * `curl -X GET -H "Content-Type: application/json" -H "Accept:application/json" http://rest.clone.earth/users`
* `POST` `/users` create a new user
  * `curl -X POST -H "Content-Type: application/json" -H "Accept:application/json" -d "{\"name\": \"gabr13l\", \"email\": \"test@example.com\"}" http://rest.clone.earth/users`
* `GET`	`/users/:id` display a specific user
  * `curl -X GET -H "Content-Type: application/json" -H "Accept:application/json" http://rest.clone.earth/users/gabr13l`
* `PATCH/PUT`	`/users/:id` update a specific user
  * `curl -X PUT -H "Content-Type: application/json" -H "Accept:application/json" -d "{\"name\": \"gabriel\"}" http://rest.clone.earth/users/gabr13l`
* `DELETE` `/users/:id` delete a specific user
  * `curl -X DELETE -H "Content-Type: application/json" -H "Accept:application/json" http://rest.clone.earth/users/gabriel`

#### Clone

* `GET`	`/users/:id/clones` display a list of all clones for a user
* `POST` `/users/:id/clones` create a new clone for a user
* `GET`	`/users/:id/clones/:id` display a specific clone for a user
* `PATCH/PUT`	`/users/:id/clones/:id` update a specific clone for a user
* `DELETE` `/users/:id/clones/:id` delete a specific clone for a user
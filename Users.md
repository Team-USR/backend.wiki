### Creating a new user 

To create a new user you will have to create a new `POST` request to the following URL: `https://project-run.herokuapp.com/users`.
The body of the request should contain the name, email and password.
A sample JSON of the request is:

```json
{
  "name":"John Doe",
  "email":"john.doe@gmail.com",
  "password":"dkjIUm21"
}
```

The response will be a JSON again. A sample is provided below:
```json
{
  "id": 4,
  "name": "John Doe",
  "email": "john.doe@gmail.com",
  "password_digest": "$2a$10$XtDtrOH2Pq0fV/g60yNQF.3jafd6I/TX8KeDzL94onQpbCIc53i.2",
  "created_at": "2017-02-21T20:06:44.583Z",
  "updated_at": "2017-02-21T20:06:44.583Z"
}
```

### Editing an user (Authenticated resource) - need update at the moment
`PATCH` to `https://project-run.herokuapp.com/users/ for updating user with. This is an authenticated resource so you will receive a `401` if the token sent doesn't have modifying permissions for that user.

The params permitted are the following
```json
{
      "name":"John Doe",
      "email":"john.doe@gmail.com",
      "password":"dkjIUm21"
}
```

### Showing which groups are managed by the user (Authenticated resource)
`GET` request to `https://project-run.herokuapp.com/users/mine/groups` 
A sample response for this request: 
```json
[
  {
    "id": 1,
    "name": "Group use2",
    "creator": "mihnea@gmail.com"
  },
  {
    "id": 2,
    "name": "Group us2",
    "creator": "mihnea@gmail.com"
  }
]
```

### Showing in which groups the user is in (Authenticated resource)
`GET` request to `https://project-run.herokuapp.com/users/mine/groups_in` 
A sample response for this request: 
```json
[
  {
    "id": 1,
    "name": "Group use2",
    "creator": "mihnea@gmail.com"
  },
  {
    "id": 2,
    "name": "Group us2",
    "creator": "mihnea@gmail.com"
  }
]
```

### Showing all user's quizzes from all groups (Authenticated resource)

`GET` request to `https://project-run.herokuapp.com/users/mine/quizzes`

```json
[
  {
    "id": 3,
    "title": "My quiz",
    "status": "not_started"
  }
]
```

### Searching for a user 

`POST` request at `https://project-run.herokuapp.com/users/search` with the following parameters:

```json
{
  "input": "what_to_look_for"
}
```

The request will return the best match for name and email and alternative matched for name and email.

### Creating a new group (Authenticated resource)
Creating a new `Group` can be done by making a `POST` request to `https://project-run.herokuapp.com/groups` with the following parameters :
```json
{
    "name": "Name of the Group"
}
```

### Adding/Removing an user to a group (Authenticated resource)
Making an user part of a group can be done by making a `POST` request to `https://project-run.herokuapp.com/groups/[group_id]/add?user_id=[user_id]`

Removing an user from a group can be done by making a `POST` request to``https://project-run.herokuapp.com/groups/[group_id]/delete?user_id=[user_id]`

### Showing the quizzes that belong to a group (Authenticated resource)
If you want to list all the quizzes that are available in a certain group you can do so by making a `GET` request to `https://project-run.herokuapp.com/groups/[group_id]/quizzes`.
A sample response to that kind of request could be : 

```json
[
  {
    "id": 1,
    "title": "My quiz 1"
  },
  {
    "id": 7,
    "title": "My quiz 2"
  }
]
```


### Updating the quizzes for a group (Authenticated resource)
`POST` request to `https://project-run.herokuapp.com/groups/[group_id]/quizzes_update` with the following format
```json
{
  "quizzes": [quiz_id_1, ..., quiz_id_n]
}
```
### Destroying a group
`DELETE` to `https://project-run.herokuapp.com/groups/[group_id]`

### Showing the students in a group
`GET` request to `https://project-run.herokuapp.com/groups/[group_id]/students`

Sample response: 
```json
[
  {
    "id": 2,
    "name": "m",
    "email": "m@gmail.com"
  }
]
```

### Updating the students in a group
`POST` request to `https://project-run.herokuapp.com/groups/[group_id]/users_update` with the following parameters:

```json
{
          "users": [
            user.id,
            user1.id,
            user2.id
          ]
        }
```
To bear in mind that the users array that you pass to the request should always include the admins of the group.
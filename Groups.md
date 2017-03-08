### Creating a new group
Creating a new `Group` can be done by making a `POST` request to `https://project-run.herokuapp.com/groups` with the following parameters :
```json
{
    "name": "Name of the Group"
}
```

### Adding/Removing an user to a group
Making an user part of a group can be done by making a `POST` request to `https://project-run.herokuapp.com/groups/[group_id]/add?user_id=[user_id]`

Removing an user from a group can be done by making a `POST` request to``https://project-run.herokuapp.com/groups/[group_id]/delete?user_id=[user_id]`

### Showing the quizzes that belong to a group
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


### Updating the quizzes for a group
`POST` request to `https://project-run.herokuapp.com/groups/[group_id]/quizzes_update` with the following format
```
[
  quiz_id_1, ..., quiz_id_n
]
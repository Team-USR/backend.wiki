A session has the following properties:
* `quiz_id`
* `user_id`
* `state` which can be either `in_progress` or `submitted`
* `metadata` a JSON with the completed questions and their answers that follows the same structure as before (for sample JSONs/requests, see the methods below)
* `score` only if the state is `submitted`!

A new session will be created when [show](https://github.com/Team-USR/backend/wiki/Quizzes#getting-a-specific-quiz) is called.

### Saving a session (Authenticated resource)

`POST` request to `https://project-run.herokuapp.com/quizzes/:id/save`
Will take a JSON with the session and it will save it
```json
{
    "questions":[
        {
            "id": 1,
            "answer_id": 1
        },
        {
            "id": 3,
            "answer_ids":[
                6,
                7
                ]
            
        }
        ]
}
```

Response

```json
{
  "state": "in_progress",
  "metadata": {
    "1": {
      "answer_id": 1
    },
    "3": {
      "answer_ids": [
        6,
        7
      ]
    }
  }
}
```

### Submitting a quiz (Authenticated resource)

When submitting a quiz (was previously called `check`), the session associated to the quiz will change its `state` from `in_progress` to `submitted`. For more details on how to `submit` go [here](https://github.com/Team-USR/backend/wiki/Quizzes#checking-the-answers-of-a-quiz)
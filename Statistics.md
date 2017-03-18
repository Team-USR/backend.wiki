### Getting average score for quizzes in each group created by user (Authenticated resource)

`GET` request to `https://project-run.herokuapp.com/statistics/average_marks_groups`
Response:
```json
[
          {
            "group_id": 1,
            "group_name": "My first group,
            "average": 5.5
          },
          {
            "group_id": 2,
            "group_name": "My second group",
            "average": 3
          }
        ]
```
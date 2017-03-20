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
			"id": 36,
			"answer_id": 61
		},
		{
			"id": 37,
			"pairs":[
            {
               "left_choice_id": "vV90HjE",
               "right_choice_id": "MGZfc9k"
            },
            {
               "left_choice_id": "jgmDXvE",
               "right_choice_id": "KLDiI40"
            }
         ]
		},
		{
			"id": 38,
			"answer_ids": [
				63,
				64
				]
		},
		{
			"id": 39,
			"answer": [
	              "main",
	              "sentence",
	              "here",
	              "is"
	            ]
		},
		{
			"id": 40,
			"answer_gaps": [
				"text 1",
				"text 2",
				"text 3"]
		}
		]
}
```

Response

```json
{
  "state": "in_progress",
  "metadata": {
        "36": {
			"answer_id": 61
		},
		"37": {
			"pairs":[
            {
               "left_choice_id": "vV90HjE",
               "right_choice_id": "MGZfc9k"
            },
            {
               "left_choice_id": "jgmDXvE",
               "right_choice_id": "KLDiI40"
            }
         ]
		},
		"38": {
			"answer_ids": [
				63,
				64
				]
		},
		"39": {
			"answer": [
	              "main",
	              "sentence",
	              "here",
	              "is"
	            ]
		},
		"40": {
			"answer_gaps": [
				"text 1",
				"text 2",
				"text 3"]
		}
  }
}
```

### Submitting a quiz (Authenticated resource)

When submitting a quiz (was previously called `check`), the session associated to the quiz will change its `state` from `in_progress` to `submitted`. For more details on how to `submit` go [here](https://github.com/Team-USR/backend/wiki/Quizzes#checking-the-answers-of-a-quiz)
# USR API Documentation


## Authentication
We use JWT for authentication
### Getting a token
`POST` request to `https://project-run.herokuapp.com/user_token`.

The request will include a JSON with an `auth` object that has the `email` and `password` of the user.

The response will be a JSON again. A sample is provided below:
```json
{
  "jwt": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODc3OTcwMDksInN1YiI6MX0.yNXQ5uS2-vx1jIgYD60uNPkZk-qkAndZlBRTocvoAPM"
}
```

Authenticated resources will have `Authenticated resource` in the title

### Using authentication
You need to send the JWT token as an `Authorization` header as following `Bearer jwt_token`.
Example for the JWT from the last response 
`Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODc3OTcwMDksInN1YiI6MX0.yNXQ5uS2-vx1jIgYD60uNPkZk-qkAndZlBRTocvoAPM` (more details here https://jwt.io/introduction/)


Example authentication route:
`GET` request to `https://project-run.herokuapp.com/test`
Will return `401` status if `Unauthorised`, otherwise 200 with a success status

## Users
### Creating a new user 

To create a new user you will have to create a new `POST` request to the following URL: `https://project-run.herokuapp.com/users`.
The body of the request should contain the name, email and password.
A sample JSON of the request is:

```json
{
   "user":{
      "name":"John Doe",
      "email":"john.doe@gmail.com",
      "password":"dkjIUm21"
   }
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

### Editing an user (Authenticated resource)
`PATCH` to `https://project-run.herokuapp.com/users/:id` for updating user with `:id`. This is an authenticated resource so you will receive a `401` if the token sent doesn't have modifying permissions for that user.

The params permitted are the following
```json
{
   "user":{
      "name":"John Doe",
      "email":"john.doe@gmail.com",
      "password":"dkjIUm21"
   }
}
```

## Quiz
### Creating a quiz (Authenticated resource)

`POST` request to `https://project-run.herokuapp.com/quizzes`.
#### Request:
```json
{
      "quiz": {
        "title": "My quiz",
        "questions_attributes": [
          {
            "question": "Question 1",
            "type": "single_choice",
            "answers_attributes": [
              {
                "answer": "Answer 1",
                "is_correct": false
              },
              {
                "answer": "Answer 2",
                "is_correct": true
              }
            ]
          },
          {
            "question": "Question 2",
            "type": "match",
            "pairs_attributes": [
              {
                "left_choice": "left 1",
                "right_choice": "right 1"
              },
              {
                "left_choice": "left 2",
                "right_choice": "right 2"
              }
            ]
          },
          {
            "question": "Question 3",
            "type": "multiple_choice",
            "answers_attributes": [
              {
                "answer": "Answer 1",
                "is_correct": false
              },
              {
                "answer": "Answer 2",
                "is_correct": true
              },
              {
                "answer": "Answer 3",
                "is_correct": true
              },
              {
                "answer": "Answer 4",
                "is_correct": false
              },
              {
                "answer": "Answer 5",
                "is_correct": false
              }
            ]
          },
          {
            "question": "Question 4",
            "type": "mix",
            "sentences_attributes": [
              {
                "text": "main sentence is here",
                "is_main": true
              },
              {
                "text": "sentence main here is",
                "is_main": false
              },
              {
                "text": "main sentence here is",
                "is_main": false
              }
            ]
          },
          {
            "question": "Question 5",
            "type": "cloze",
            "cloze_sentence_attributes": {
              "text": "test {1} before {2} after {3}"
            },
            "gaps_attributes": [
              {
                "gap_text": "text 1",
                "hint_attributes":
                  {
                    "hint_text": "hint 1"
                  }
              },
              {
                "gap_text": "text 2"
              },
              {
                "gap_text": "text 3"
              }
            ]
          }
        ]
      }
    }
```
#### Response:
```json
{
  "id": 18,
  "title": "My quiz",
  "questions": [
    {
      "id": 36,
      "question": "Question 1",
      "type": "single_choice",
      "answers": [
        {
          "id": 60,
          "answer": "Answer 1"
        },
        {
          "id": 61,
          "answer": "Answer 2"
        }
      ]
    },
    {
      "id": 37,
      "question": "Question 2",
      "left": [
        {
          "id": "vV90HjE",
          "answer": "left 2"
        },
        {
          "id": "jgmDXvE",
          "answer": "left 1"
        }
      ],
      "right": [
        {
          "id": "KLDiI40",
          "answer": "right 1"
        },
        {
          "id": "MGZfc9k",
          "answer": "right 2"
        }
      ],
      "type": "match"
    },
    {
      "id": 38,
      "question": "Question 3",
      "type": "multiple_choice",
      "answers": [
        {
          "id": 62,
          "answer": "Answer 1"
        },
        {
          "id": 63,
          "answer": "Answer 2"
        },
        {
          "id": 64,
          "answer": "Answer 3"
        },
        {
          "id": 65,
          "answer": "Answer 4"
        },
        {
          "id": 66,
          "answer": "Answer 5"
        }
      ]
    },
    {
      "id": 39,
      "question": "Question 4",
      "type": "mix",
      "words": [
        "main",
        "sentence",
        "is",
        "here"
      ]
    },
    {
      "id": 40,
      "question": "Question 5",
      "type": "Questions::Cloze",
      "sentence": "test {1} before {2} after {3}"
    }
  ]
}
```

### Getting all quizzes

`GET` request to `https://project-run.herokuapp.com/quizzes`

### Getting a specific quiz

`GET` request to `https://project-run.herokuapp.com/quizzes/:id`

### Checking the answers of a quiz

`POST` request to `https://project-run.herokuapp.com/quiz/:id/check`

```json
Sample JSON request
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

And a sample response:

```json
[
  {
    "id": 36,
    "correct": true,
    "correct_answer": 61
  },
  {
    "id": 37,
    "correct": true,
    "correct_pairs": [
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
    "correct": true,
    "correct_answers": [
      63,
      64
    ]
  },
  {
    "id": 39,
    "correct": true,
    "correct_sentences": [
      "main sentence here is",
      "sentence main here is",
      "main sentence is here"
    ]
  },
  {
    "id": 40,
    "correct": false,
    "correct_gaps": [
      "text 3",
      "text 2",
      "text 1"
    ]
  }
]
```

## Groups
Creating a new `Group` can be done by making a `POST` request to `https://project-run.herokuapp.com/groups` with the following parameters :
```json
{
    "name": "Name of the Group"
}
```

### Adding/Removing an user to a group
Making an user part of a group can be done by making a `POST` request to `https://project-run.herokuapp.com/groups/[group_id]/add?user_id=[user_id]`

Removing an user from a group can be done by making a `POST` request to``https://project-run.herokuapp.com/groups/[group_id]/delete?user_id=[user_id]`
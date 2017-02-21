# USR API Documentation
## Users
### Creating a new user 

To create a new user you will have to create a new `POST` request to the following URL: `https://project-run.herokuapp.com/users`.
The body of the request should contain the name, email and password.
A sample JSON of the request is:
```
{
   "user":{
      "name":"John Doe",
      "email":"john.doe@gmail.com",
      "password":"dkjIUm21"
   }
}
```

The response will be a JSON again. A sample is provided below:
```
{
  "id": 4,
  "name": "John Doe",
  "email": "john.doe@gmail.com",
  "password_digest": "$2a$10$XtDtrOH2Pq0fV/g60yNQF.3jafd6I/TX8KeDzL94onQpbCIc53i.2",
  "created_at": "2017-02-21T20:06:44.583Z",
  "updated_at": "2017-02-21T20:06:44.583Z"
}
```

## Quiz
### Creating a quiz

`POST` request to `https://project-run.herokuapp.com/quizzes`.

#### Sample JSON for the request (has all the types of questions that are currently implemented):
```
{
  "quiz": {
    "title": "My quiz",
    "questions_attributes": [
      {
        "question": "Question 1",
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
        }
    ]
  }
}
```

#### Response:
```
{
  "id": 6,
  "title": "My quiz",
  "questions": [
    {
      "id": 10,
      "question": "Question 1",
      "type": "multiple_choice",
      "answers": [
        {
          "id": 22,
          "answer": "Answer 5"
        },
        {
          "id": 21,
          "answer": "Answer 4"
        },
        {
          "id": 20,
          "answer": "Answer 3"
        },
        {
          "id": 19,
          "answer": "Answer 2"
        },
        {
          "id": 18,
          "answer": "Answer 1"
        }
      ]
    },
    {
      "id": 11,
      "question": "Question 1",
      "type": "single_choice",
      "answers": [
        {
          "id": 24,
          "answer": "Answer 2"
        },
        {
          "id": 23,
          "answer": "Answer 1"
        }
      ]
    },
    {
      "id": 12,
      "question": "Question 2",
      "left": [
        {
          "id": "WoW0nS0", // Unique ID to be used by the front end
          "answer": "left 1"
        },
        {
          "id": "yjriFaM",
          "answer": "left 2"
        }
      ],
      "right": [
        {
          "id": "QSpKSFs",
          "answer": "right 1"
        },
        {
          "id": "sU5ccVM",
          "answer": "right 2"
        }
      ],
      "type": "match"
    }
  ]
}
```

### Getting a quiz
`GET` request to `https://project-run.herokuapp.com/quizzes/:id`. You can also get all the quizzes available by making a `GET` request to `https://project-run.herokuapp.com/quizzes/`.
#### Sample request and response
URL: `https://project-run.herokuapp.com/quizzes/6`.
Response:
```
{
  "id": 6,
  "title": "My quiz",
  "questions": [
    {
      "id": 10,
      "question": "Question 1",
      "type": "multiple_choice",
      "answers": [
        {
          "id": 22,
          "answer": "Answer 5"
        },
        {
          "id": 21,
          "answer": "Answer 4"
        },
        {
          "id": 20,
          "answer": "Answer 3"
        },
        {
          "id": 19,
          "answer": "Answer 2"
        },
        {
          "id": 18,
          "answer": "Answer 1"
        }
      ]
    },
    {
      "id": 11,
      "question": "Question 1",
      "type": "single_choice",
      "answers": [
        {
          "id": 24,
          "answer": "Answer 2"
        },
        {
          "id": 23,
          "answer": "Answer 1"
        }
      ]
    },
    {
      "id": 12,
      "question": "Question 2",
      "left": [
        {
          "id": "WoW0nS0",
          "answer": "left 1"
        },
        {
          "id": "yjriFaM",
          "answer": "left 2"
        }
      ],
      "right": [
        {
          "id": "QSpKSFs",
          "answer": "right 1"
        },
        {
          "id": "sU5ccVM",
          "answer": "right 2"
        }
      ],
      "type": "match"
    }
  ]
}
```

### Checking the answers of a quiz

`POST` request to `https://project-run.herokuapp.com/quiz/:id/check`

```
Sample JSON request
{
   "questions":[
      // single_choice
      {
         "id": 11, // id of the question
         "answer_id": 8
      },
      // match
      {
         "id": 12,
         "pairs":[
            {
               "left_choice_id": sU5ccVM,
               "right_choice_id": WoW0nS0
            },
            {
               "left_choice_id": yjriFaM,
               "right_choice_id": sU5ccVM
            }
         ]
      },
      // multiple_choice
      {
         "id":15,
         "answer_ids":[
            18,
            19
         ]
      }
   ]
}
```

And a sample response:

```
[
  {
    "id": 144,
    "correct": false,
    "correct_answer": 143
  },
  {
    "id": 145,
    "correct": true,
    "correct_answers": [
      145
    ]
  },
  {
    "id": 146,
    "correct": true,
    "correct_pairs": [
      {
        "left_choice_id": "nxY42Io",
        "right_choice_id": "pQgsn1k"
      },
      {
        "left_choice_id": "QszYLpY",
        "right_choice_id": "iCU32PE"
      },
      {
        "left_choice_id": "cPxptoc",
        "right_choice_id": "eLquggI"
      }
    ]
  }
]
```
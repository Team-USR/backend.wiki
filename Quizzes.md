### Getting all quizzes

`GET` request to `https://project-run.herokuapp.com/quizzes`

### Getting user's quizzes (Authenticated resource)
`GET` request to `https://project-run.herokuapp.com/quizzes/mine`

### Getting a specific quiz (Authenticated resource

`GET` request to `https://project-run.herokuapp.com/quizzes/:id`
### Response
A dictionary with two objects:
* `quiz`
* `quiz_session`
Example:
```json
{
   "quiz":{
      "id":18,
      "title":"My quiz",
      "attempts": 1,
      "release_date": "2017-03-17",
      "questions":[
         {
            "id":36,
            "question":"Question 1",
            "type":"single_choice",
            "points": 1,
            "answers":[
               {
                  "id":60,
                  "answer":"Answer 1"
               },
               {
                  "id":61,
                  "answer":"Answer 2"
               }
            ]
         },
         {
            "id":37,
            "question":"Question 2",
            "points": 1,
            "match_default": "default",
            "left":[
               {
                  "id":"vV90HjE",
                  "answer":"left 2"
               },
               {
                  "id":"jgmDXvE",
                  "answer":"left 1"
               }
            ],
            "right":[
               {
                  "id":"KLDiI40",
                  "answer":"right 1"
               },
               {
                  "id":"MGZfc9k",
                  "answer":"right 2"
               }
            ],
            "type":"match"
         },
         {
            "id":38,
            "question":"Question 3",
            "type":"multiple_choice",
            "points": 1,
            "answers":[
               {
                  "id":62,
                  "answer":"Answer 1"
               },
               {
                  "id":63,
                  "answer":"Answer 2"
               },
               {
                  "id":64,
                  "answer":"Answer 3"
               },
               {
                  "id":65,
                  "answer":"Answer 4"
               },
               {
                  "id":66,
                  "answer":"Answer 5"
               }
            ]
         },
         {
            "id":39,
            "question":"Question 4",
            "type":"mix",
            "points": 1,
            "words":[
               "main",
               "sentence",
               "is",
               "here"
            ]
         },
         {
            "id":40,
            "question":"Question 5",
            "type":"Questions::Cloze",
            "points": 1,
            "sentence":"test {1} before {2} after {3}"
         }
      ]
   },
   "quiz_session":{
      "state":"in_progress",
      "metadata":{
         "1":{
            "answer_id":1
         },
         "3":{
            "answer_ids":[
               6,
               7
            ]
         }
      }
   }
}
```

### Creating a quiz (Authenticated resource)

`POST` request to `https://project-run.herokuapp.com/quizzes`.
#### Request:
```json
{
      "quiz": {
        "title":"My quiz",
        "attempts": 1,
        "release_date": "2017-03-17",
        "questions_attributes": [
          {
            "question": "Question 1",
            "type": "single_choice",
            "points": 1,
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
            "points": 1,
            "match_default_attributes": 
            	{
            		"default_text": "default"
            	},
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
            "points": 1,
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
            "points": 1,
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
            "points": 1,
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
          },
          {
            "question": "Question 6",
            "type": "cross",
            "metadata_attributes": {
              "width": 4,
              "height": 4
            },
            "rows_attributes": [
              {
                "row": "*abc"
              },
              {
                "row": "*h*d"
              },
              {
                "row": "*e*f"
              },
              {
                "row": "***g"
              }
            ],
            "hints_attributes": [
              {
                "hint": "abc",
                "row": 0,
                "column": 1,
                "across": true
              },
              {
                "hint": "h",
                "row": 1,
                "column": 1,
                "across": false
              },
              // etc...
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
  "release_date": "2017-03-17",
  "questions": [
    {
      "id": 36,
      "question": "Question 1",
      "type": "single_choice",
      "points": 1,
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
      "points": 1,
      "match_default": "default",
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
      "points": 1,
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
      "points": 1,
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
      "points": 1,
      "sentence": "test {1} before {2} after {3}"
    }
  ]
}
```

### Submitting the answers of a quiz

`POST` request to `https://project-run.herokuapp.com/quiz/:id/submit`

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
{
  "points": 4,
  "feeedback": [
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
}
```

### Getting a quiz for edit (Authenticated Resource)
`GET` request to `https://project-run.herokuapp.com/quizzes/:id/edit`

If the quiz is already published you will receive an error.

You need this request because the `show` action (`GET` request to `https://project-run.herokuapp.com/quiz/:id`) doesn't include things like the correct sentence, the pairs for match questions etc. - This will return all the details you need - including ids.

### Updating a Quiz (Authenticated resource)

`PATCH` request to `https://project-run.herokuapp.com/quiz/:id`
If the quiz is already published you will receive an error.
The format is exactly the same as `create` - questions sent will override existing questions

### Assigning a Quiz to a specific Group

In order to make make a quiz available in a certain group you can do a `POST` request to `https://project-run.herokuapp.com/quizzes/[quiz_id]/for_groups`. 
A sample request params will contatin the ids of the groups like this: 
```json
{
 groups: [id1, id2] 
}
```
If the request tries to assign a quiz to a group again or the specified groups don't exist, the response body will contatin an error.

### Publish a quiz (Authenticated resource)
`POST` request to `https://project-run.herokuapp.com/quizzes/:quiz_id/publish`. 

### Destroying a quiz
`DELETE` to `https://project-run.herokuapp.com/quizzes/[quiz_id]`

### Showing all the quiz sessions for a quiz
`GET` request to `https://project-run.herokuapp.com/quizzes/:quiz_id/start`.

Sample response:
```json
{
  "quiz": {
    "id": 7,
    "title": "My quiz",
    "attempts": 5,
    "creator": "test1@gmail.com",
    "creator_name": "test1"
  },
  "sessions": [
    {
      "state": "submitted",
      "created_at": "Created on 03/16/2017 at 04:35PM",
      "last_updated": "Last updated on 03/16/2017 at 04:37PM",
      "score": 0
    },
    {
      "state": "in_progress",
      "created_at": "Created on 03/16/2017 at 04:37PM",
      "last_updated": "Last updated on 03/16/2017 at 04:37PM"
    }
  ]
}
```
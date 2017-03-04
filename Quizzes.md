### Getting all quizzes

`GET` request to `https://project-run.herokuapp.com/quizzes`

### Getting user's quizzes (Authenticated Resource)
`GET` request to `https://project-run.herokuapp.com/quizzes/mine`

### Getting a specific quiz

`GET` request to `https://project-run.herokuapp.com/quizzes/:id`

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

### Getting a quiz for edit (Authenticated Resource)
`GET` request to `https://project-run.herokuapp.com/quiz/:id/edit`

You need this request because the `show` action (`GET` request to `https://project-run.herokuapp.com/quiz/:id`) doesn't include things like the correct sentence, the pairs for match questions etc. - This will return all the details you need - including ids.

### Updating a Quiz (Authenticated Resource)

`PATCH` request to `https://project-run.herokuapp.com/quiz/:id`

The format is fairly similar to the create request. The only difference is the following - if you want to edit an existing model (question, answer, pair etc.) you have to include `id:` in it's hash.
If you want to destroy a model you have to add property `_destroy: 1` to it's hash

Example of adding a new question (at the end right now - will add ordering later)
```json
{
	"quiz": {
		"questions_attributes": [
			{
				"question": "text",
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
			}
		]
	}
}
```

Example of updating the quiz title
```json
{
  "quiz": {
    "title": "new title"
  }
}
```

Example of removing a question
```json
{
	"quiz": {
		"questions_attributes": [
			{
				"id": "6",
				"_destroy": "1"
			}
		]
	}
}
```

Example of editing a question's question attribute
```json
{
	"quiz": {
		"questions_attributes": [
			{
				"id": "5",
				"question": "new question"
			}
		]
	}
}
```
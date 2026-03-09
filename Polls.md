# Polls

## Endpoints Overview

| Method           | Endpoint                                      | Description             |
|:----------------:|-----------------------------------------------|:-----------------------:|
| `GET`            | [/api/poll/active](#apipollactive)            | Get active polls        |
| `POST`           | [/api/poll/{pollId}/vote](#apipollpollidvote) | Vote on a poll          |
| `POST`           | [/api/poll/create](#apipollcreate)            | Create a poll           |
| `PATCH` `DELETE` | [/api/poll/{pollId}](#apipollpollid)          | Update or delete a poll |

---

## `api/poll/active`

| Method | Status Code | Description  | Response Body `text/plain` |
|:------:|:-----------:|:------------:|:--------------------------:|
| GET    | 200         | Active polls | Array of Poll objects      |
| GET    | 401         | Unauthorized | "You are not authorized"   |

**Response Body** `json`

```json
[
    {
        "id": "integer",
        "authorId": "integer",
        "question": "string",
        "options": [
            { 
                "optionId": "integer",
                "optionText": "string",
                "voteCount": "integer" 
            }
        ],
        "votedOn": "integer"
    }
]
```

---

## `api/poll/{pollId}/vote`

| Method | Status Code | Description    | Response Body `text/plain` |
|:------:|:-----------:|:--------------:|:--------------------------:|
| POST   | 200         | User voted     | "Vote recorded"            |
| POST   | 400         | Invalid option | "Invalid option"           |
| POST   | 409         | Already voted  | "User already voted"       |
| POST   | 404         | Poll not found | "Poll not found"           |
| POST   | 401         | Unauthorized   | "You are not authorized"   |

**Request Body** `multipart/form-data`

| Field    | Type    |
|:--------:|---------|
| pollId   | integer |
| optionId | integer |

---

## `api/poll/create`

| Method | Status Code | Description      | Response Body `text/plain`      |
|:------:|:-----------:|:----------------:|:-------------------------------:|
| POST   | 200         | Poll created     | "Poll created"                  |
| POST   | 400         | User not found   | "User not found"                |
| POST   | 400         | Low rank level   | "Rank level too low"            |
| POST   | 400         | Invalid options  | "At least 2 options are needed" |
| POST   | 400         | Missing question | "A question is needed"          |
| POST   | 401         | Unauthorized     | "You are not authorized"        |

**Request Body** `multipart/form-data`

| Field                         | Type    |
|-------------------------------|---------|
| question                      | string  |
| options["integer"].optionText | integer |

---

## `api/poll/{pollId}`

| Method | Status Code | Description          | Response Body `text/plain`                |
|:------:|:-----------:|:--------------------:|:-----------------------------------------:|
| PATCH  | 200         | Updated Poll         | "Poll updated"                            |
| PATCH  | 200         | No changes were made | "No changes were made to the poll"        |
| PATCH  | 400         | Poll not found       | "Poll not found"                          |
| PATCH  | 400         | Not poll owner       | "You are not allowed to update this poll" |
| PATCH  | 401         | Unauthorized         | "You are not authorized"                  |
| -      | -           | -                    | -                                         |

**Request Body** `multipart/form-data`

| Field                         | Type    |
|-------------------------------|---------|
| question                      | string  |
| options["integer"].optionText | integer |

| Method | Status Code | Description          | Response Body `text/plain`                |
|:------:|:-----------:|:--------------------:|:-----------------------------------------:|
| DELETE | 204         | Deleted poll         | -                                         |
| DELETE | 403         | Not poll owner       | "You are not allowed to delete this poll" |
| DELETE | 404         | Poll not found       | "Poll not found"                          |
| DELETE | 401         | Unauthorized         | "You are not authorized"                  |

**Path**

| Parameter | Type    |
|-----------|---------|
| `pollId`  | integer |
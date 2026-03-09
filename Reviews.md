# Reviews

## Endpoints Overview

| Method           | Endpoint                                                    | Description             |
|:----------------:|-------------------------------------------------------------|:-----------------------:|
| `GET` `POST`     | [/api/recipe/{recipeId}/reviews](#apireciperecipeidreviews) | Get or add reviews      |
| `PATCH` `DELETE` | [/api/review/{reviewId}](#apireviewreviewid)                | Update or delete review |

---

## `api/recipe/{recipeId}/reviews`

| Method | Status Code | Description      | Response Body `text/plain`              |
|:------:|:-----------:|:----------------:|:---------------------------------------:|
| GET    | 200         | Reviews          | Array of Review objects                 |
| GET    | 404         | Recipe not found | "Recipe not found"                      |

**Response Body** `json`

```json
[
    {
        "recipeId": "integer",
        "userId": "integer",
        "stars": "integer",
        "comment": "string",
        "createdAt": "DateTime",
        "updatedAt": "DateTime"
    }
]
```

| Method | Status Code | Description      | Response Body `text/plain`              |
|:------:|:-----------:|:----------------:|:---------------------------------------:|
| POST   | 201         | Added review     | "Review created"                        |
| POST   | 409         | Already reviewed | "You have already reviewed this recipe" |
| POST   | 400         | Invalid stars    | "Invalid stars value"                   |
| POST   | 404         | Recipe not found | "Recipe not found"                      |
| POST   | 401         | Unauthorized     | "You are not authorized"                |

**Request Body** `multipart/form-data`

| Field   | Type    |
|:-------:|---------|
| stars   | integer |
| comment | string  |

**Path**

| Parameter  | Type    |
|------------|---------|
| `recipeId` | integer |

---

## `api/review/{reviewId}`

| Method | Status Code | Description          | Response Body `text/plain`                  |
|:------:|:-----------:|:--------------------:|:-------------------------------------------:|
| PATCH  | 200         | Updated review       | "Review updated"                            |
| PATCH  | 200         | No changes were made | "No changes were made to the review"        |
| PATCH  | 400         | Not review owner     | "You are not allowed to edit this review"   |
| PATCH  | 400         | Review not found     | "Review not found"                          |
| PATCH  | 401         | Unauthorized         | "You are not authorized"                    |

**Request Body** `multipart/form-data`

| Field   | Type    |
|:-------:|---------|
| stars   | integer |
| comment | string  |

| Method | Status Code | Description          | Response Body `text/plain`                  |
|:------:|:-----------:|:--------------------:|:-------------------------------------------:|
| DELETE | 204         | Deleted review       | -                                           |
| DELETE | 403         | Not review owner     | "You are not allowed to delete this review" |
| DELETE | 404         | Review not found     | "Review not found"                          |
| DELETE | 401         | Unauthorized         | "You are not authorized"                    |

**Path**

| Parameter  | Type    |
|------------|---------|
| `reviewId` | integer |
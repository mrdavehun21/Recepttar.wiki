
# Recipes

## Endpoints Overview

| Method                 | Endpoint                                                    | Description                     |
|:----------------------:|-------------------------------------------------------------|:-------------------------------:|
| `GET`                  | [/api/recipe/all](#apirecipeall)                            | Get all recipes                 |
| `GET`                  | [/api/recipe/recipes](#apireciperecipes)                    | Get own recipes                 |
| `POST`                 | [/api/recipe/create](#apirecipecreate)                      | Create a recipe                 |
| `GET`                  | [/api/recipe/{recipeId}/image](#apireciperecipeidimage)     | Get recipe image                |
| `GET` `PATCH` `DELETE` | [/api/recipe/{recipeId}](#apireciperecipeid)                | Get, update, or delete a recipe |
| `GET`                  | [/api/recipe/search](#apirecipesearch)                      | Search recipes                  |
| `GET`                  | [/api/user/favorites](#apiuserfavorites)                    | Get favorite recipes            |
| `POST` `DELETE`        | [/api/user/favorites/{recipeId}](#apiuserfavoritesrecipeid) | Add or remove a favorite        |

---

## `api/recipe/all`

| Method | Status Code | Description | Response Body           |
|:------:|:-----------:|:-----------:|:-----------------------:|
| GET    | 200         | All recipes | Array of Recipe objects |

**Response Body** `json`

```json
[
    {
        "recipeId": "integer",
        "title": "string",
        "description": "string",
        "difficulty": "string",
        "timeMinutes": "integer",
        "servings": "integer",
        "isExpensive": "bool",
        "isVegan": "bool",
        "type": "string",
        "createdAt": "DateTime",
        "dishPicture": "string URL",
        "authorId": "integer",
        "ingredients": [
            { 
                "id": "integer", 
                "ingredientName": "string",
                "quantity": "float",
                "measurementUnit": "string"
            }
        ],
        "steps": [
            { 
                "stepNumber": "integer",
                "stepDescription": "string" 
            }
        ]
    }
]
```

---

## `api/recipe/recipes`

| Method | Status Code | Description            | Response Body `text/plain`    |
|:------:|:-----------:|:----------------------:|:-----------------------------:|
| GET    | 200         | User's recipes         | Array of Recipe objects       |
| GET    | 401         | Unauthorized           | "You are not authorized"      |

---

## `api/recipe/create`

| Method | Status Code | Description          | Response Body `text/plain`            |
|:------:|:-----------:|:--------------------:|:-------------------------------------:|
| POST   | 201         | Created a new recipe | "Recipe created"                      |
| POST   | 400         | Invalid time         | "Time must be greater than 0"         |
| POST   | 400         | Invalid servings     | "Servings must be greater than 0"     |
| POST   | 400         | Missing ingredients  | "At least one ingredient is required" |
| POST   | 400         | Missing steps        | "At least one step is required"       |
| POST   | 400         | Missing Picture      | "A dish picture is required"          |
| POST   | 401         | Unauthorized         | "You are not authorized"              |

**Request Body** `multipart/form-data`

| Field                                  | Type    | Required |
|:--------------------------------------:|---------|:--------:|
| title                                  | string  | &#9745;  |
| description                            | string  | &#9745;  |
| difficulty                             | string  | -        |
| timeMinutes                            | integer | &#9745;  |
| servings                               | integer | &#9745;  |
| isExpensive                            | bool    | -        |
| isVegan                                | bool    | -        |
| type                                   | string  | -        |
| dishPicture                            | File    | &#9745;  |
| ingredients["integer"].id              | integer | &#9745;  |
| ingredients["integer"].quantity        | float   | &#9745;  |
| ingredients["integer"].measurementUnit | string  | &#9745;  |
| steps["integer"].stepNumber            | integer | &#9745;  |
| steps["integer"].stepDescription       | string  | &#9745;  |

---

## `api/recipe/{recipeId}/image`

| Method | Status Code | Description       | Response Body `text/plain` |
|:------:|:-----------:|:-----------------:|:--------------------------:|
| GET    | 200         | Recipe            | Recipe object              |
| GET    | 404         | Recipe not found  | "Recipe not found"         |

**Path**

| Parameter  | Type    |
|------------|---------|
| `recipeId` | integer |

---

## `api/recipe/{recipeId}`

| Method | Status Code | Description          | Response Body `text/plain`                  |
|:------:|:-----------:|:--------------------:|:-------------------------------------------:|
| GET    | 200         | Recipe               | Recipe object                               |
| GET    | 404         | Recipe not found     | "Recipe not found"                          |
| -      | -           | -                    | -                                           |
| DELETE | 204         | Deleted recipe       | -                                           |
| DELETE | 404         | Recipe not found     | "Recipe not found"                          |
| DELETE | 403         | Not recipe owner     | "You are not allowed to delete this recipe" |
| DELETE | 401         | Unauthorized         | "You are not authorized"                    |

**Response Body** `json`

```json
{
    "recipeId": "integer",
    "title": "string",
    "description": "string",
    "difficulty": "string",
    "timeMinutes": "integer",
    "servings": "integer",
    "isExpensive": "bool",
    "isVegan": "bool",
    "type": "string",
    "createdAt": "DateTime",
    "dishPicture": "string URL",
    "authorId": "integer",
    "ingredients": [
        { 
            "id": "integer", 
            "ingredientName": "string",
            "quantity": "float",
            "measurementUnit": "string"
        }
    ],
    "steps": [
        { 
            "stepNumber": "integer",
            "stepDescription": "string" 
        }
    ]
}
```

| Method | Status Code | Description          | Response Body `text/plain`                  |
|:------:|:-----------:|:--------------------:|:-------------------------------------------:|
| PATCH  | 200         | Updated recipe       | "Recipe updated"                            |
| PATCH  | 200         | No changes were made | "No changes were made to the recipe"        |
| PATCH  | 400         | Recipe not found     | "Recipe not found"                          |
| PATCH  | 400         | Not recipe owner     | "You are not allowed to edit this recipe"   |
| PATCH  | 401         | Unauthorized         | "You are not authorized"                    |

**Request Body** `multipart/form-data`

| Field                                  | Type    | Required |
|:--------------------------------------:|---------|:--------:|
| title                                  | string  | &#9745;  |
| description                            | string  | &#9745;  |
| difficulty                             | string  | -        |
| timeMinutes                            | integer | &#9745;  |
| servings                               | integer | &#9745;  |
| isExpensive                            | bool    | -        |
| isVegan                                | bool    | -        |
| type                                   | string  | -        |
| dishPicture                            | File    | &#9745;  |
| ingredients["integer"].id              | integer | &#9745;  |
| ingredients["integer"].quantity        | float   | &#9745;  |
| ingredients["integer"].measurementUnit | string  | &#9745;  |
| steps["integer"].stepNumber            | integer | &#9745;  |
| steps["integer"].stepDescription       | string  | &#9745;  |

**Path**

| Parameter  | Type    |
|------------|---------|
| `recipeId` | integer |

---

## `api/recipe/search`

| Method | Status Code | Description       | Response Body `text/plain` |
|:------:|:-----------:|:-----------------:|:--------------------------:|
| GET    | 200         | Searched recipes  | Array of Recipe objects    |

### Example Request

`api/recipe/search?type=dessert&difficulty=easy&isVegan=true&isExpensive=true&search=chocolate&ingredients=1,2`

### Query Parameters

| Parameter     | Type    |
|---------------|---------|
| `difficulty`  | string  |
| `type`        | string  |
| `isVegan`     | boolean |
| `isExpensive` | boolean |
| `search`      | string  |
| `ingredients` | integer |

---

## `api/user/favorites`

| Method | Status Code | Description             | Response Body `text/plain`  |
|:------:|:-----------:|:-----------------------:|:---------------------------:|
| GET    | 200         | User's favorite recipes | Array of Recipe objects     |
| GET    | 401         | Unauthorized            | "You are not authorized"    |

**Response Body** `json`

```json
[
    {
        "recipeId": "integer",
        "title": "string",
        "description": "string",    
        "dishPicture": "string URL",
    }
]
```

---

## `api/user/favorites/{recipeId}`

| Method | Status Code | Description            | Response Body `text/plain`    |
|:------:|:-----------:|:----------------------:|:-----------------------------:|
| POST   | 200         | Added to favorites     | "Recipe added to favorites"   |
| POST   | 404         | Recipe not found       | "Recipe not found"            |
| POST   | 409         | Already in favorites   | "Recipe already in favorites" |
| POST   | 401         | Unauthorized           | "You are not authorized"      |
| -      | -           | -                      | -                             |
| DELETE | 204         | Removed from favorites | -                             |
| DELETE | 404         | Not in favorites       | "Recipe not in favorites"     |
| DELETE | 401         | Unauthorized           | "You are not authorized"      |

**Path**

| Parameter  | Type    |
|------------|---------|
| `recipeId` | integer |
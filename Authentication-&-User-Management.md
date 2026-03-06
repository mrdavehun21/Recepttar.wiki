# Authentication & User Management

## Endpoints Overview

| Method        | Endpoint                                                                         | Description                        |
|:-------------:|----------------------------------------------------------------------------------|:----------------------------------:|
| `POST`        | [/api/user/register](#apiuserregister)                                           | Register a new user                |
| `GET`         | [/api/user/checkEmail](#apiusercheckemail)                                       | Check if an email exists           |
| `GET`         | [/api/user/isLoggedIn](#apiuserisloggedin)                                       | Check login status                 |
| `POST`        | [/api/user/login](#apiuserlogin)                                                 | Log in                             |
| `POST`        | [/api/user/logout](#apiuserlogout)                                               | Log out                            |
| `GET` `PATCH` | [/api/user/profile](#apiuserprofile)                                             | Get or update own profile          |
| `GET`         | [/api/user/profile/{userId}](#apiuserprofileuserid)                              | Get another user's profile         |
| `GET`         | [/api/user/profile/profilepicture](#apiuserprofileprofilepicture)                | Get own profile picture            |
| `GET`         | [/api/user/profile/profilepicture/{userId}](#apiuserprofileprofilepictureuserid) | Get another user's profile picture |

---

## `api/user/register`

| Method | Status Code | Description                | Response Body `text/plain`            |
|:------:|:-----------:|:--------------------------:|:-------------------------------------:|
| POST   | 201         | Created a new user account | "User created"                        |
| POST   | 400         | Email exists               | "User already exists with this email" |
| POST   | 400         | Missing fields             | -                                     |

**Request Body** `multipart/form-data`

| Field    | Type   | Required |
|----------|--------|:--------:|
| name     | string | &#9745;  |
| email    | string | &#9745;  |
| password | string | &#9745;  |

---

## `api/user/checkEmail`

| Method | Status Code | Description       | Response Body `text/plain` |
|:------:|:-----------:|:-----------------:|:--------------------------:|
| GET    | 200         | Email exists      | "Email exists"             |
| GET    | 400         | Missing parameter | "Email is required"        |
| GET    | 404         | Email not found   | "Email not found"          |

### Example request

`api/user/checkEmail?email=info@recepttar.hu`

### Query Parameters

| Parameter | Type    |
|-----------|---------|
| `email`   | string  |

---

## `api/user/isLoggedIn`

| Method | Status Code | Description       | Response Body `text/plain` |
|:------:|:-----------:|:-----------------:|:--------------------------:|
| GET    | 200         | User is logged in | "User is logged in"        |
| GET    | 401         | Unauthorized      | "You are not authorized"   |

---

## `api/user/login`

| Method | Status Code | Description         | Response Body `text/plain`  |
|:------:|:-----------:|:-------------------:|:---------------------------:|
| POST   | 200         | User is logged in   | "User is logged in"         |
| POST   | 401         | Invalid credentials | "Invalid email or password" |
| POST   | 400         | Missing fields      | -                           |  

**Request Body** `multipart/form-data`

| Field    | Type   | Required |
|----------|--------|:--------:|
| email    | string | &#9745;  |
| password | string | &#9745;  |

---

## `api/user/logout`

| Method | Status Code | Description        | Response Body `text/plain`  |
|:------:|:-----------:|:------------------:|:---------------------------:|
| POST   | 200         | User is logged out | "User is logged out"        |
| POST   | 401         | Unauthorized       | "You are not authorized"    |

---

## `api/user/profile`

| Method | Status Code | Description          | Response Body `text/plain`                 |
|:------:|:-----------:|:--------------------:|:------------------------------------------:|
| GET    | 200         | Got user's profile   | Profile object                             |
| GET    | 404         | User not found       | "User not found"                           |
| GET    | 400         | Email exists         | "Email exists"                             |
| GET    | 401         | Unauthorized         | "You are not authorized"                   |

**Response Body** `json`

```json
{
    "id": "integer",
    "fullName": "string",
    "bio": "string",
    "profilepicture": "string URL",
    "rank": "string"
}
```

| Method | Status Code | Description          | Response Body `text/plain`                 |
|:------:|:-----------:|:--------------------:|:------------------------------------------:|
| PATCH  | 200         | Updated profile      | "User profile updated"                     |
| PATCH  | 200         | No changes were made | "No changes were made to the user profile" |
| PATCH  | 400         | Email exists         | "Email exists"                             |
| PATCH  | 401         | Unauthorized         | "You are not authorized"                   |

**Request Body** `multipart/form-data`

| Field          | Type   |
|----------------|--------|
| name           | string |
| email          | string |
| password       | string |
| bio            | string |
| profilePicture | string |

---

## `api/user/profile/{userId}`

| Method | Status Code | Description        | Response Body `text/plain` |
|:------:|:-----------:|:------------------:|:--------------------------:|
| GET    | 200         | Got user's profile | Profile object             |
| GET    | 404         | User not found     | "User not found"           |

**Response Body** `json`

```json
{
    "id": "integer",
    "fullName": "string",
    "bio": "string",
    "profilepicture": "string URL",
    "rank": "string"
}
```

**Path**

| Parameter | Type    |
|-----------|---------|
| `userId`  | integer |

---

## `api/user/profile/profilepicture`

| Method | Status Code | Description              | Response Body `text/plain`  |
|:------:|:-----------:|:------------------------:|:---------------------------:|
| GET    | 200         | User's image             | image/jpeg                  |
| GET    | 400         | User's picture not found | "Profile picture not found" |
| GET    | 400         | User not found           | "User not found"            |
| GET    | 401         | Unauthorized             | "You are not authorized"    |

---

## `api/user/profile/profilepicture/{userId}`

| Method | Status Code | Description              | Response Body `text/plain`  |
|:------:|:-----------:|:------------------------:|:---------------------------:|
| GET    | 200         | User's image             | image/jpeg                  |
| GET    | 400         | User's picture not found | "Profile picture not found" |
| GET    | 400         | User not found           | "User not found"            |

**Path**

| Parameter | Type    |
|-----------|---------|
| `userId`  | integer |

# Ingredients & Measurements

## Endpoints Overview

| Method | Endpoint                                              | Description              |
|:------:|-------------------------------------------------------|:------------------------:|
| `GET`  | [/api/ingredient/search](#apiingredientsearch)        | Search ingredients       |
| `GET`  | [/api/ingredient/units](#apiingredientunits)          | Get measurement units    |

## `api/ingredient/search`

| Method | Status Code | Description  | Response Body               |
|:------:|:-----------:|:------------:|:---------------------------:|
| GET    | 200         | Ingredients  | Array of Ingredient objects |

### Example Request

`api/ingredient/search?search=chocolate`

### Query Parameters

| Parameter     | Type    |
|---------------|---------|
| `search`      | string  |

---

## `api/ingredient/units`

| Method | Status Code | Description | Response Body                    |
|:------:|:-----------:|:-----------:|:--------------------------------:|
| GET    | 200         | Units       | Array of MeasurementUnit objects |

**Response Body** `json`

```json
[
    "string"
]
```
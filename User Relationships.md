This page describes APIs related to **followings** and **followers** of users.

## Retrieve a user's followings

`GET users/{id}/relationship/followings/`

`GET users/current/relationship/followings/`

### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user, or literal value `current` referring to the currently authenticated user.

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of followings per page (up to 100). Defaults to `10`. |
| order | String | No | `'DESC'` | Order of retrieved followings. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| orderby | String | No | `'date'` | Field used to sort followings. Currently accepts `'date'` only. Defaults to `'date'`. |

### Response

```
[
  {
    user: 1, // User ID. Embeddable as `(object) User`.
    relationship: 2 // Relationship ID. Embeddable as `(object) Relationship`.
  },

  ...
]
```

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of followings (before pagination). |
| X-API-TotalPages | Total number of pages available. |

## Retrieve a user's followers

`GET users/{id}/relationship/followers/`

`GET users/current/relationship/followers/`

### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user, or literal value `current` referring to the currently authenticated user.

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of followers per page (up to 100). Defaults to `10`. |
| order | String | No | `'DESC'` | Order of retrieved followers. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| orderby | String | No | `'date'` | Field used to sort followers. Currently accepts `'date'` only. Defaults to `'date'`. |

### Response

```
[
  {
    user: 1, // User ID. Embeddable as `(object) User`.
    relationship: 2 // Relationship ID. Embeddable as `(object) Relationship`.
  },

  ...
]
```

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of followers (before pagination). |
| X-API-TotalPages | Total number of pages available. |

## Make the current user follow another user

`POST users/current/relationship/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| id | Integer | Yes | `12` | ID of the user to follow. |

### Response

**Success**

`(object) Relationship`

**Failure**

`(object) Error`

## Make the current user unfollow another user

`DELETE users/current/relationship/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| id | Integer | Yes | `12` | ID of the user to unfollow. |

### Response

**Success**

`(object) Relationship`

The relationship that was successfully deleted will be returned.

**Failure**

`(object) Error`

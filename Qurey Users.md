This page describes the APIs related to querying user data.

## Retrieve a single user

`GET users/{id}/`

`GET users/current/`

### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user, or literal value `current` referring to the currently authenticated user.

### Response

`(object) User`

## Query users

`GET users/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of users per page (up to 100). Defaults to `10`. |
| order | String | No | `'DESC'` | Order of retrieved users. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| orderby | String | No | `'followers'` | Field used to sort users. Accepts `'followers'` or `'posts'`. Defaults to `'followers'`. |
| search | String | No | `'programming'` | Keywords used to search for users. Matches user nickname and personal motto. |
| domain | String | No | `'my-domain'` | Find a user with personal domain. If provided, at most one user will be returned. |

### Response

`[ (object) User, ... ]`

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of users (before pagination). |
| X-API-TotalPages | Total number of pages available. |

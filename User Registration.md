This page describes endpoints that are related to user registration.

User registration consists of two steps:

1. **Submit basic user information** (email, username and password) to make a registration request. The server will generate a case to temporarily store the registration data, and a random verification code associated with the case will be sent to the user via email immediately. The case ID will be returned to the client in the HTTP response.
2. **Complete the registration** by providing the case ID from step 1 and the verification code the user received via email.

## Make a registration request

`POST users/register/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| email | String | Yes | `'me@bing.org'` | User email. |
| password | String | Yes | `'thePassword'` | User password. Must be at least 6 characters long. |
| username | String | Yes | `'user-name'` | Username. Only `[a-zA-Z0-9_\-]` are allowed. |
| captcha | Object | Yes | `{ flag: 'xxx', ... }` | Captcha object. See the 'Captcha' page. |

### Response

**Success**

`(object) Case`

**Failure**

`(object) Error`

If the error is related to a specific field, the `Error` object includes a `field` key indicating the cause. Possible values are `email`, `username`, or `password`.

## Confirm a new user

`POST users/`

After a registration request is made, a case is generated. To complete registration, the case ID and associated verification code must be provided.

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| case | Integer | Yes | `12` | ID of the case. |
| code | String | Yes | `'123456'` | Verification code the user received via email. (Attention: this is a **string**.) |

### Response

**Success**

`(object) User`

The response includes the HTTP header `X-API-Token`, which contains the session token.

**Failure**

`(object) Error`

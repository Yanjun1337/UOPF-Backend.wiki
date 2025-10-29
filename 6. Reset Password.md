If a user forgets their password, the client can help reset it by using the APIs described below.

To reset a user's password involves two steps:

1. **Submit the user's email** to make a password reset request. The server will generate a case, and a random verification code associated with the case will be sent to the user via email immediately. The case ID will be returned to the client in the HTTP response.
2. **Reset the password** by providing the case ID from step 1, the verification code the user received via email and the new password.

## Make a password reset request

`POST users/reset/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| email | String | Yes | `'y_deng1@u.pacific.edu'` | User email. |
| captcha | Object | Yes | `{ flag: 'xxx', ... }` | Captcha object. See the 'Captcha' page. |

### Response

**Success**

`(object) Case`

**Failure**

`(object) Error`

## Reset a user's password

`POST users/reset/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| case | Integer | Yes | `12` | ID of the case. |
| code | String | Yes | `'123456'` | Verification code the user received via email. (Attention: this is a **string**.) |
| password | String | No | `'newPassword'` | New user password. Must be at least 6 characters long. |

If the `password` parameter is **not provided**, the server will only verify whether the verification code is valid without changing the password.

### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

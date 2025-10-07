If a user forget their password, the client can help reset it by taking advantage of the APIs described below.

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
| password | String | No | `'newPassword'` | New user password. |

If the `password` parameter is not provided, the server will only verify whether the verification code is valid without changing the password.

### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

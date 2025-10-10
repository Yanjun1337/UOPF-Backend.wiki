The client can use the APIs described below to help the currently authenticated user change their password.

To change password of the current user involves two steps:

1. **Make a password change request** for the current user. The server will generate a case and immediately send a verification code associated with that case to the user via email.
2. **Change password** for the current user by providing the case ID from step 1, the verification code the user received via email, and the new password.

> Attention: The current login session will be invalidated after the password is changed. The client should prompt the user to sign in again with the new password.

## Make a request to change password of the current user

`POST users/current/authorization/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| type | String | Yes | `'password'` | Always provide `'password'`. |

### Response

**Success**

`(object) Case`

**Failure**

`(object) Error`

## Update password of the current user

`POST users/current/meta/password/`

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| case | Integer | Yes | `12` | ID of the case. |
| code | String | Yes | `'123456'` | Verification code the user received via email. (Attention: this is a **string**.) |
| value | String | No | `'myVeryComplexNewPassword'` | New password. Must meet the same requirements as during registration. |

If the `value` parameter is **not provided**, the server will only verify whether the verification code is valid without updating the password.

### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

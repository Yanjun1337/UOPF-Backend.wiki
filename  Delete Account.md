The client can use the API described below to help a user delete their account.

Account deletion consists of four steps:

1. **Check whether an account deletion application is already pending review** for the current user. If an application is already under review, the client should notify the user and **not** display the UI for next steps.
2. **Make an account deletion request** for the current user. The server will generate a case and immediately send a verification code associated with that case to the user via email.
3. **Apply to delete the account** for the current user by providing the case ID from step 2 and the verification code the user received via email.
4. **Wait for review.** The account will be permanently deleted after an administrator reviews the deletion application. The review result will be sent to the user via email, and the client does not need to handle it further.

> Attention: only the currently authenticated user can request to delete their own account.

## Check whether an account deletion application for the current user already exists

`GET users/current/unregister/`

### Exists

`(object) Case`

### Does not exist

HTTP 404 would be returned.

## Make an account deletion request for the current user

`POST users/current/authorization/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| type | String | Yes | `'unregister'` | Always provide `'unregister'`. |

## Apply to delete the account for the current user

`POST users/current/unregister/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| case | Integer | Yes | `12` | ID of the case. |
| code | String | Yes | `'123456'` | Verification code the user received via email. (Attention: this is a **string**.) |

### Response

**Success**

`(object) Case`

**Failure**

`(object) Error`

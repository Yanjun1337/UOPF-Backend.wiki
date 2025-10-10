The client can use the APIs described below to help the currently authenticated user change their email.

To change email of the current user involves three steps:

1. **Make an email change request** for the current user. The server will generate a case (case 1) and immediately send a verification code associated with that case to the user's current (old) email.
2. **Verify new email** by providing the case ID from step 1, the verification code the user received via old email and the new email. The server will generate another case (case 2) and immediately send a verification code associated with that case to the user's new email.
3. **Update email** of the current user by providing the case ID from step 2, the verification code the user received via new email.

## Make a request to change email of the current user

`POST users/current/authorization/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| type | String | Yes | `'email'` | Always provide `'email'`. |

### Response

**Success**

`(object) Case`

**Failure**

`(object) Error`

## Verify new email of the current user

`POST users/current/meta/email/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| case | Integer | Yes | `12` | ID of case 1. |
| code | String | Yes | `'123456'` | Verification code the user received via old email. (Attention: this is a **string**.) |
| value | String | No | `'y_deng1@gmail.com'` | New email. |

If the `value` parameter is **not provided**, the server will only verify whether the verification code is valid without updating the email.

### Response

**Success (when `value` was provided)**

`(object) Case`

**Success (when `value` was not provided)**

`(object) User`

**Failure**

`(object) Error`

## Update email of the current user
`POST cases/confirm/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| case | Integer | Yes | `12` | ID of case 2. |
| code | String | Yes | `'123456'` | Verification code the user received via new email. (Attention: this is a **string**.) |

### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

The client can use the APIs on this page to update data of the currently authenticated user.

For fields that require multiple steps to update, the case mechanism must be used.

## Update a basic field of the current user

`POST users/current/meta/{key}/`

### Interpolation

`{key}`

| Value | Description |
| - | - |
| `nickname` | Update nickname. |
| `motto` | Update personal motto. |
| `domain` | Update personal domain. |
| `understood` | Mark a user guidance as completed. See the 'User Guidances' page. |

### Parameters for `nickname`

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| value | String | Yes | `'Good Guy'` | New nickname. |

### Parameters for `motto`

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| value | String | Yes | `'Happy every day.'` | New personal motto. |

### Parameters for `domain`

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| value | String | Yes | `'my-domain'` | New personal domain. |

### Parameters for `understood`

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| value | String | Yes | `'editor'` | Newly completed guidance. |

### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

## Update nickname and domain of the current user together

`POST users/current/meta/nickname-and-domain/`

This endpoint allows updating both nickname and personal domain of the current user in a single request.

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| nickname | String | No | `'Good Guy'` | New nickname. |
| domain | String | No | `'my-domain'` | New personal domain. |

### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

## Update a pictorial field of the current user

`POST users/current/meta/{key}/`

### Interpolation

`{key}`

| Value | Description |
| - | - |
| `avatar` | Update user avatar. The uploaded image will be automatically cropped to a square. |
| `background` | Update background image of the profile page. |

### Parameters

See the 'Upload Image' page.

### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

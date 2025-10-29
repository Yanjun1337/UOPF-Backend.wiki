The client can use the APIs described below to manage likes and dislikes on posts and comments.

## Like a post or comment as the current user

`POST like/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| id | Integer | Yes | `36` | ID of the post or comment to like. |

### Response

**Success**

`(object) Like`

**Failure**

`(object) Error`

## Withdraw a like from a post or comment as the current user

`DELETE like/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| id | Integer | Yes | `36` | ID of the post or comment from which to withdraw the like. |

### Response

**Success**

`(object) Like`

The like that was withdrawn successfully will be returned.

**Failure**

`(object) Error`

## Dislike a post or comment as the current user

`POST dislike/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| id | Integer | Yes | `36` | ID of the post or comment to dislike. |

### Response

**Success**

`(object) Like`

**Failure**

`(object) Error`

## Withdraw a dislike from a post or comment as the current user

`DELETE dislike/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| id | Integer | Yes | `36` | ID of the post or comment from which to withdraw the dislike. |

### Response

**Success**

`(object) Like`

The dislike that was withdrawn successfully will be returned.

**Failure**

`(object) Error`

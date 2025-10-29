This page describes the APIs related to comments of posts.

## Query comments of a post

`GET comments/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| post | Integer | Yes | `2` | ID of the post that the retrieved comments belong to. |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of comments per page (up to 100). Defaults to `10`. |
| order | String | No | `'DESC'` | Order of retrieved comments. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| orderby | String | No | `'date'` | Field used to sort comments. Accepts `'date'`, `'likes'`, or `'replies'`. Defaults to `'date'`. |
| parent | Integer | No | `22` | ID of the parent comment. Set to `0` to retrieve only top-level comments. Set to `NULL` to retrieve comments regardless of parent. Defaults to `NULL`. |
| withChildren | Boolean | No | `FALSE` | If set to `TRUE`, child comments will be included in the `children` field of their parent. Defaults to `FALSE`. |

### Response

```
[
  (object) Comment,
  ...
]
```

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of comments (before pagination). |
| X-API-TotalPages | Total number of pages available. |

## Query children of a top-level comment

`GET comments/{id}/children/`

### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific comment.

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `5` | Number of comments per page (up to 20). Defaults to `5`. |
| order | String | No | `'DESC'` | Order of retrieved comments. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| orderby | String | No | `'date'` | Field used to sort comments. Accepts `'date'`, `'likes'`, or `'replies'`. Defaults to `'date'`. |
| exclude | Array | No | `[ 2, 4 ]` | IDs of comments to exclude from the results. Also accepts a comma-separated string such as `'2,4'`. Up to 100 items. |

### Response

```
[
  (object) Comment,
  ...
]
```

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of comments (before pagination). |
| X-API-TotalPages | Total number of pages available. |

## Retrieve a single comment

`GET comments/{id}/`

### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific comment.

### Response

```
(object) Comment
```

## Publish a comment on a post as the current user

`POST comments/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| post | Integer | Yes | `12` | ID of the post on which the comment is published. |
| content | String | Yes | `'Interesting.'` | Content of the comment in plain text format. Up to 140 characters (emoji count as one character). |
| parent | Integer | No | `55` | ID of a comment to which this comment replies. |
| images | Array | No | `[ 14, 15 ]` | IDs of images uploaded with the Image Uploading API. Up to 9 items. The order of elements matters. |

### Response

**Success**

`(object) Comment`

**Failure**

`(object) Error`

## Delete a comment of the current user

`DELETE comments/`

> Attention: When a comment is deleted, all of its child comments will be deleted automatically.

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| id | Integer | Yes | `53` | ID of the comment to delete. |

### Response

**Success**

`(object) Comment`

The comment that was successfully deleted will be returned.

**Failure**

`(object) Error`

## Edit a comment of the current user

`POST comments/{id}/`

### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific comment.

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| content | String | No | `'New content.'` | New content of the comment. Must meet the same requirements as during publishing. |
| images | Array | No | `[ 12, 13 ]` | IDs of images uploaded with the Image Uploading API. Must meet the same requirements as during publish. |

### Response

**Success**

`(object) Comment`

**Failure**

`(object) Error`

## Upload an image as the current user (for use in a comment)

`POST comments/upload/`

The uploaded image will be reserved for later use in a comment.

### Parameters

See the 'Upload Image' page.

### Response

**Success**

`(object) Image`

**Failure**

`(object) Error`

## Report a comment as the current user

`POST users/current/case/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| type | String | Yes | `'report'` | Always provide `'report'`. |
| id | Integer | Yes | `12` | ID of the comment to report. |
| cause | String | Yes | `'The contents of this comment violates one of the community rules.'` | Reason for reporting. |

### Response

**Success**

`(object) Case`

**Failure**

`(object) Error`

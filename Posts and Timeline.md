This page describes the APIs related to posts. It also includes the API to load the timeline for the currently authenticated user.

## Query posts

`GET posts/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of posts per page (up to 100). Defaults to `10`. |
| order | String | No | `'DESC'` | Order of retrieved posts. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| orderby | String | No | `'date'` | Field used to sort posts. Accepts `'date'`, `'likes'`, `'reposts'` or `'comments'`. Defaults to `'date'`. |
| parent | Integer | No | `55` | ID of the parent post. Set to the ID of a post to retrieve reposts of that post. Set to `0` to retrieve only top-level (non-repost) posts. Set to `NULL` to retrieve all posts regardless of whether they are top-level or reposts. Defaults to `NULL`. |
| user | Integer | No | `0` | ID of the user who published the retrieved posts. Set to `0` or `NULL` to retrieve all posts regardless of author. Defaults to `NULL`. |
| search | String | No | `'Book'` | Keyword(s) used to search for posts. Matches title and content. |
| specific | Array | No | `[ 2, 4 ]` | IDs of specific posts (up to 100). Also accepts a comma-separated string such as `'2,4'`. Used to retrieve arbitrary posts by ID. Retrieved posts will still be constrained by other parameters, so pagination and sorting will apply. |
| indexed | Boolean | No | `FALSE` | If set to `TRUE`, retrieved posts will be returned as an object indexed by post ID instead of an array. Default to `FALSE`. Data embedding with `'[]'` will still works, even as this parameter is set to `TRUE`. |

### Response

**When `indexed` was set to `FALSE` (default)**

```
[
  (object) Post,
  ...
]
```

**When `indexed` was set to `TRUE`**

```
{
  12: (object) Post,
  ...
}
```

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of posts (before pagination). |
| X-API-TotalPages | Total number of pages available. |

## Retrieve a single post

`GET posts/{id}/`

### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific post.

### Response

```
(object) Post
```

## Publish a post as the current user

`POST posts/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| title | String | Yes | `'My favorite food'` | Title of the post. Length will be validated by the server. |
| content | String | Yes | `'<p>I want to share all my favorite food in this post.</p>'` | Content of the post in HTML format. Length and format will be validated strictly by the server. |
| images | Array | No | `[ 12, 13 ]` | IDs of images uploaded with the Image Uploading API. These images can be referenced in the `content` of this post using `<img>` tag (images that are not listed here will be filtered out). |

### Response

**Success**

`(object) Post`

**Failure**

`(object) Error`

## Publish a mini post or a repost as the current user

`POST posts/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| content | String | Yes | `'What a day!'` | Contents of the mini post or the repost in plain text format. Up to 140 characters (emoji count as one character). |
| parent | Integer | No | `12` | ID of the parent post. Provide this when publishing a repost. |
| images | Array | No | `[ 12, 13 ]` | IDs of images uploaded with the Image Uploading API. Up to 9 items. The order of elements matters. |

### Response

**Success**

`(object) Post`

**Failure**

`(object) Error`

## Delete a post of the current user

`DELETE posts/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| id | Integer | Yes | `12` | ID of the post to delete. |

### Response

**Success**

`(object) Post`

The post that was successfully deleted will be returned.

**Failure**

`(object) Error`

## Edit a post of the current user

`POST posts/{id}/`

### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific post.

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| title | String | No | `'New title'` | New title of the post. Only available for article post. Must meet the same requirements as during publishing. |
| content | String | No | `'New contents.'` | New content of the post. Must meet the same requirements as during publishing. |
| images | Array | No | `[ 12, 13 ]` | New IDs of images uploaded with the Image Uploading API. Must meet the same requirements as during publishing. |

### Response

**Success**

`(object) Post`

**Failure**

`(object) Error`

## Upload an image as the current user (for use in a post)

`POST posts/upload/`

The uploaded image will be reserved for later use in a post.

### Parameters

See the 'Upload Image' page.

### Response

**Success**

`(object) Image`

**Failure**

`(object) Error`

## Retrieve timeline of the current user

`GET users/current/timeline/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of posts per page (up to 100). Defaults to `10`. |

### Response

```
[
  (object) Post,
  ...
]
```

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of posts (before pagination). |
| X-API-TotalPages | Total number of pages available. |

## Report a post as the current user

`POST users/current/case/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| type | String | Yes | `'report'` | Always provide `'report'`. |
| id | Integer | Yes | `12` | ID of the post to report. |
| cause | String | Yes | `'The contents of this post violates one of the community rules.'` | Reason for reporting. |

### Response

**Success**

`(object) Case`

**Failure**

`(object) Error`

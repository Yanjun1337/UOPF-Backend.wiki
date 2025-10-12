The client can use the APIs described below to pull notifications for the currently authenticated user.

There are three types of notifications:

- **Repost** — triggered when one of the user’s posts is reposted.
- **Comment** — triggered when one of the user’s comments is replied to.
- **Like** — triggered when one of the user’s posts or comments is liked.

The client can display each type separately using type-specific APIs, and/or show an aggregate view of all types using the type-mixed API.

## Retrieve all notifications of the current user

`GET users/current/notifications/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of notifications per page (up to 100). Defaults to `10`. |

### Response

```
[
  // A notification generated when one of the user’s posts is reposted.
  {
    type: 'repost',
    repost: (object) Post // The post created when someone reposted one of the user’s posts.
  },

  // A notification generated when one of the user's comments is replied to.
  {
    type: 'comment',
    comment: (object) Comment // The comment created when someone replied to one of the user's comments.
  },

  // A notification genearated when one of the user’s posts or comments is liked.
  {
    type: 'like',
    like: (object) Like // The like.
  },

  ...
]
```

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of notifications (before pagination). |
| X-API-TotalPages | Total number of pages available. |

## Retrieve repost notifications of the current user

`GET users/current/notifications/reposts/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of notifications per page (up to 100). Defaults to `10`. |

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
| X-API-Total | Total number of notifications (before pagination). |
| X-API-TotalPages | Total number of pages available. |

## Retrieve comment notifications of the current user

`GET users/current/notifications/comments/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of notifications per page (up to 100). Defaults to `10`. |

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
| X-API-Total | Total number of notifications (before pagination). |
| X-API-TotalPages | Total number of pages available. |

## Retrieve like notifications of the current user

`GET users/current/notifications/likes/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of notifications per page (up to 100). Defaults to `10`. |

### Response

```
[
  (object) Like,
  ...
]
```

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of notifications (before pagination). |
| X-API-TotalPages | Total number of pages available. |

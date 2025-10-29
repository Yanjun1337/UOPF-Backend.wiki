This page introduces several endpoints that cannot be classified under other categories.

## Retrieve trending topics

`GET misc/topics/`

### Response

```
[
  {
    title: 'Basketball',
    posts: 2414 // Number of posts under this topic.
  },

  ...
]
```

The response includes up to 7 topics.

## Retrieve recommended users

`GET misc/recommended/users/`

### Response

```
[
  {
    user: (object) User,
    cause: 'Followed by your friend(s).'
  },

  ...
]
```

The response includes up to 7 users.

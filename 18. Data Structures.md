This page describes the data structures used by endpoints.

## Editable

This structure represents an editable HTML field.

```
Editable = {
  // User-submitted original content. Usually used to fill an input control. Provided only if the currently authenticated user has permission to edit it.
  raw: 'Lorem ipsum.',

  // Server-processed content. Can be safely inserted into a webpage as HTML without additional validation and filtering, since illegal tags and attributes are already stripped by the server.
  rendered: '<p>Lorem ipsum.</p>'
}
```

## User

This structure represents a user.

```
User = {
  id: 53,

  // Nickname of the user.
  nickname: (object) Editable {
    raw: 'Audra<p>Ada',
    rendered: 'Audra&lt;p&gt;Ada'
  },

  // Motto of the user. Not provided if unset.
  motto: (object) Editable {
    raw: 'Carpe diem',
    rendered: '<p>Carpe diem</p>'
  },

  domain: 'test', // Personal domain. Not provided if unset.
  avatar: 'https://example.com/assets/xx.png', // URL of the user's avatar. Not provided if unset.
  background: 'https://example.com/assets/xx.png' // URL of the background image. Not provided if unset.

  // Private data. Provided only if the currently authenticated user has permission to edit this user.
  private: {
    registrationTime: 123456789, // Time of registration.
    username: 'name-for-login', // Username.
    email: 'audra@example.com', // Email address.
    canChangeDomain: true, // Whether this user can still modify their personal domain.
    understood: [ 'editor', 'center' ], // Completed user guidances. See the User Guidances page.
    unreadNotifications: 12, // Number of unread notifications.

    // Information about the last login. Not provided if the user has never logged in.
    lastLogin: {
      location: 'San Francisco',
      address: '46.82.174.69',
      time: 123456789
    },

    // Provided only if the user is currently blocked.
    blocked: {
      closing: 123456789, // Time when the blocking ends.
      cause: 'Publishes advertisements.' // Reason for blocking.
    },

    // Provided only if the user is currently deactivated.
    deactivated: {
      closing: 123456789, // Time when the deactivation ends.
      cause: 'Violates the Terms and Conditions.' // Reason for deactivation.
    }
  },

  // Statistics about the user.
  statistics: {
    followings: 12, // Number of followings.
    followers: 242, // Number of followers.
    posts: 24, // Number of posts the user has published.
    likes: 234, // Total number of likes the user has received.
    reposts: 142 // Total number of reposts of the user's posts.
  },

  // The relationship between the currently authenticated user and this user. Provided only if the currently authenticated user follows this user.
  relationship: 13 // Embeddable as `(object) Relationship`.
}
```

## Relationship

This structure represents a relationship between two users, meaning one user follows another.

```
Relationship = {
  id: 1,
  time: 123456789, // Time when the relationship was established.

  // User who follows.
  subject: 12, // Embeddable as `(object) User`.

  // User who is followed.
  object: 123 // Embeddable as `(object) User`.
}
```

## Post

This structure represents a post.

A post can be either a **short post** or a **long post**. if a `Post` contains the `title` field, it is a long post; otherwise, it is a short post.

A post can also be either a **top-level post** or a **non-top-level post** (a repost). If a `Post` contains the `parent` or `root` field, it is a non-top-level post; otherwise it is a top-level post.

A non-top-level is always a short post, as reposts cannot be long posts.

```
Post = {
  id: 1,
  time: 123456789, // Time when the post was published.
  modified: 123456789, // Last time the post was edited.
  status: 'publish', // Post status. Usually `'publish'`. May also be `'trashed'`, meaning the post was deleted.

  // Post title. Provided only if the post is a long post.
  title: (object) Editable,

  // Post content.
  content: (object) Editable {
    // Original post content, in plain text for short posts, or in HTML for long posts. Can be used to fill the input control when editing.
    raw: '@AudraAda is a great writer!',

    // Server-processed post content, always in HTML. See rendering rules below.
    rendered: '<p>A great piece from <a data-at="45">@stanley</a>!</p>'
  },

  // Post content combined with previous reposts in the repost chain, in HTML. Provided only if the post is a non-top-level post.
  hierarchicalRenderedContent: '<p>A great piece from <a data-at="45">@stanley</a>! // <a data-at="98">@jennifer</a>: must read. // <a data-at="12">@Kraft</a>: Wonderful work!</p>'

  // Post author.
  user: 33, // Embeddable as `(object) User`.

  // Parent post (which this post reposts). Provided only if this post is a non-top-level post.
  parent: 44, // Embeddable as `(object) Post`.

  // Top-level post in the repost tree. Provided only if this post is a non-top-level post.
  root: 34, // Embeddable as `(object) Post`.

  // Platform on which the author published the post. Provided only if successfully detected by the server
  platform: 'mobile', // Passible values are `'windows'`, `'macintosh'`, and `'mobile'`.

  // Images uploaded with the post. For short posts, the client just need to directly display them in order.
  images: [
    12, // Embeddable as `(object) Image`.
    ...
  ],

  // Statistics about the post.
  statistics: {
    views: 234, // Number of views. Updates may be delayed.
    likes: 12, // Number of likes.
    dislikes: 4, // Number of dislikes.
    comments: 2, // Number of comments.
    reposts: 4 // Number of reposts.
  },

  // The current user's like for this post. Provided only if the current user liked the post.
  currentUserLike: (object) Like,

  // The current user's dislike for this post. Provided only if the current user disliked the post.
  currentUserDislike: (object) Like
}
```

Before returning, the server **renders** the post content and places it in the `Post.content.rendered` field. Rendering involves:

1. Converting topics (e.g. #StudyWithMe) into HTML tags like `<a data-topic="StudyWithMe">#StudyWithMe</a>`. The client is supposed to recognize these and navigate to the search, pre-filling the topic when clicked. When a user clicks a topic, the client should navigate to the search page and fill the search box with it.
2. Converting user references (e.g. @AudraAda) into HTML tags like `<a data-at="43">@AudraAda</a>`, with the user ID in the `data-at` attribute.
3. Wrapping each line in `<p>` tags.
4. In the `Post.hierarchicalRenderedContent` field, a HTML tag like `<a data-image="https://example.com/assets/xxx.png">View Image</a>` may be included to represent the image inserted into a non-top-level post.

**Deleted post**

In some cases, a deleted post (e.g. a post's deleted parent) may be returned in the following form:

```
Post = {
  id: 12,
  status: 'trashed'
}
```

## Comment

This structure represents a comment.

```
Comment = {
  id: 1,
  date: 123456789, // Time when the comment was published.
  modified: 123456789, // Last time the comment was edited.
  status: 'publish', // Comment status. Usually `'publish'`. May also be `'blocked'`, meaning the comment is blocked.
  depth: 3, // Comment depth. A top-level comment is `1`, a second-level comment is `2`, and so on.
  content: (object) Editable, // Comment content. Similar to the content of a short post (See `Post.content`).

  // The post on which this comment was published.
  post: 2, // Embeddable as `(object) Post`.

  // Comment author.
  user: 4, // Embeddable as `(object) User`.

  // Parent comment (to which this comment replies). Provided only if the comment is not top-level.
  parent: 5, // Embeddable as `(object) Comment`.

  // Images uploaded with the comment.
  images: [
    12, // Embeddable as `(object) Image`.
    ...
  ],

  // Platform on which the author published the comment. Provided only if successfully detected by the server
  platform: 'mobile', // Passible values are `'windows'`, `'macintosh'`, and `'mobile'`.

  // Statistics about the comment.
  statistics: {
    likes: 12, // Number of likes.
    dislikes: 2, // Number of dislikes.
    replies: 3 // Number of replies.
  },

  // The current user's like for this comment. Provided only if the current user liked the comment.
  currentUserLike: (object) Like,

  // The current user's dislike for this comment. Provided only if the current user disliked the comment.
  currentUserDislike: (object) Like,

  // Child comments. Provided only if the `withChildren` parameter of the endpoint `GET comments/` was set to `TRUE`.
  children: {
    // Up to 3 comments will be returned.
    list: [
      (object) Comment,
      ...
    ],

    // Whether there are more comments beyond those listed above.
    hasMore: false
  }
};
```

**Blocked comment**

In some cases, a blocked comment may be returned in the following form:

```
Comment = {
  id: 1,
  status: 'blocked',

  // Comment author.
  user: 4 // Embeddable as `(object) Comment`.
}
```

## Image

This structure represents an image.

```
Image = {
  id: 1,
  time: 123456789, // Time when the image was uploaded.
  source: 'https://example.com/assets/xx.png', // URL of the image.
  type: 'image/png', // MIME type of the image.

  // User who uploaded the image.
  user: 12, // Embeddable as `(object) User`.

  // Size of the image.
  size: {
    width: 200, // Width in pixels.
    height: 500 // Height in pixels.
  }
}
```

## Like or dislike

This structure represents a like or dislike.

```
Like = Dislike = {
  id: 3,
  time: 123456789, // Time when the like or dislike was created.

  // Post or comment that the like or dislike was created for.
  item: 33, // Embeddable as `(object) Post` or `(object) Comment`.

  // User who created the like or dislike.
  user: 44 // Embeddable as `(object) User`.
}
```

## Case

This structure represents a case.

```
Case = {
  id: 44,
  type: 'unregister', // Type of the case.
  time: 123456789, // Time when the case was created.
  status: 'review', // Current status of the case.

  // User associated with the case. Provided only if this case involves a user.
  user: 12 // Embeddable as `(object) User`.
}
```

## Error

This structure represents an error.

```
Error = {
  name: 'invalidEmail', // Machine-readable identifier of the error. Provided only if this error may need to be handled separately.
  message: 'Value must be a valid email address.' // Human-readable message of the error.
}
```

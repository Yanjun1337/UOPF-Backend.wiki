This page explains how to build the administration application for University of Pacific Forum.

## Structure of pages

Beyond the login page, the administration interface should include the following pages:

- Posts
- Comments
- Topics
- Images
- Users
- Requests
  - Reports
  - Unregistrations
- Settings
  - General
  - Services
  - ……

The default home page is **Posts**.

The subpages under **Settings** are dynamic. The client must retrieve them from the server during initialization.

## Endpoints

The administration shares most APIs with the frontend, while adding several dedicated endpoints and enhancements.

### API context

When calling any endpoint in the administration context (including the login page), the HTTP header `X-API-For` must be set to `Administration`. Without this header, administration-specific features will not be enabled.

In this context, the administrator user has permission to modify all editable fields. All `Editable` structures will include `raw` field, and every user's `User.private` fields will be exposed.

### Changed endpoints

#### Get current session

`GET session/`

***Extra fields in the response**

```
{
  // Standard fields are omitted.
  ...,

  // Statistics about unhandled requests.
  requestsStatistics: {
    reports: 12, // Number of unhandled reports.
    unregistrations: 0 // Number of unhandled unregistrations.
  },

  // Subpages under Settings.
  settingsPages: {
    // Identifier and label of the General page.
    general: 'General',

    services: 'Services',
    ...
  }
}
```

#### Query posts

`GET posts/`

***Additional parameters**

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| status | String | No | `'publish'` | Status of retrieved posts. Accepts `'publish'`, `'trashed'` and `'all'`. Defaults to `'publish'`. |

***Parameter changes**

- `orderby` additionally accepts `'modified'`.

#### Query comments of a post

`GET comments/`

***Additional parameters**

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| status | String | No | `'publish'` | Status of retrieved comments. Accepts `'publish'`, `'blocked'`, `'trashed'` and `'all'`. Defaults to `'publish'`. |
| search | String | No | `'great'` | Keywords used to search for comments. Matches comment content. |
| user | Integer | No | `12` | ID of user who published retrieved comments. Set to `'NULL'` to retrieve comments regardless of author. Defaults to `'NULL'`. |

***Parameter changes**

- `post` is no longer required.
- `orderby` additionally accepts `'modified'`.

#### Query users

`GET users/`

***Additional parameters**

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| relationshipWith | Integer | No | `12` | If set to a user ID, each returned `User` will include following and follower relationships relative to that user. |

***Parameter changes**

- `orderby` additionally accepts `'registered'`.

### Additional endpoints

#### Query topics

`GET topics/`

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of topics per page (up to 100). Defaults to `10`. |
| order | String | No | `'DESC'` | Order of retrieved topics. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| orderby | String | No | `'date'` | Field used to sort topics. Accepts `'date'`, `'modified'`, or `'posts'`. Defaults to `'date'`. |
| search | String | No | `'study'` | Keywords used to search for topics. Matches topic title. |

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of topics (before pagination). |
| X-API-TotalPages | Total number of pages available. |

##### Response

```
[
  (object) Topic,
  ...
]
```

#### Query images

`GET images/`

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of images per page (up to 100). Defaults to `10`. |
| order | String | No | `'DESC'` | Order of retrieved images. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| user | Integer | No | `22` | ID of the user who uploaded retrieved images. Set to `NULL` to retrieve images regardless of uploader. Defaults to `NULL`. |
| item | Integer | No | `35` | ID of the post or comment with that retrieved images are associated. Set to `NULL` to retrieve images regardless post or comment. Defaults to `NULL`. |

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of images (before pagination). |
| X-API-TotalPages | Total number of pages available. |

##### Response

```
[
  (object) Image,
  ...
]
```

#### Query reports

`GET cases/reports/`

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of reports per page (up to 100). Defaults to `10`. |
| order | String | No | `'DESC'` | Order of retrieved reports. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| status | String | No | `'review'` | Status of retrieved reports. Set to `'review'` to retrieve reports that are pending review. Set to `'completed'` to retrieve completed reports. Set to `'all'` to retrieve all reports. Defaults to `'review'`. |
| user | Integer | No | `22` | ID of the user who submitted retrieved reports. Set to `'NULL'` to retrieve reports regardless of submitter. Defaults to `NULL`. |

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of reports (before pagination). |
| X-API-TotalPages | Total number of pages available. |

##### Response

```
[
  (object) Report,
  ...
]
```

#### Complete a report

`POST cases/reports/{id}/`

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific report.

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| status | String | Yes | `'completed'` | New status of the report. Set to `'completed'` to complete the report. |

##### Response

**Success**

`(object) Report`

**Failure**

`(object) Error`

#### Query unregistrations

`GET cases/unregisters/`

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| page | Integer | No | `1` | Number of the current page. Defaults to `1`. |
| perPage | Integer | No | `10` | Number of unregistrations per page (up to 100). Defaults to `10`. |
| order | String | No | `'DESC'` | Order of retrieved unregistrations. Accepts `'ASC'` or `'DESC'`. Defaults to `'DESC'`. |
| status | String | No | `'review'` | Status of retrieved unregistrations. Set to `'review'` to retrieve unregistrations that are pending review. Set to `'completed'` to retrieve completed unregistrations. Set to `'all'` to retrieve all unregistrations. Defaults to `'review'`. |
| user | Integer | No | `22` | ID of the user who submitted retrieved unregistrations. Set to `'NULL'` to retrieve unregistrations regardless of submitter. Defaults to `NULL`. |

**With HTTP Headers**

| Key | Description |
| - | - |
| X-API-Total | Total number of unregistrations (before pagination). |
| X-API-TotalPages | Total number of pages available. |

##### Response

**Success**

`(object) Case`

**Failure**

`(object) Error`

#### Complete an unregistration

`POST cases/unregisters/{id}/`

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific unregistration.

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| status | String | Yes | `'completed'` | New status of the unregistration. Set to `'completed'` to complete the unregistration. |

##### Response

**Success**

`(object) Case`

**Failure**

`(object) Error`

#### Delete an account

`DELETE users/`

> Attention: The administration user cannot be deleted.

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| id | Integer | Yes | `12` | ID of the user to delete. |

##### Response

**Success**

`(object) User`

The user that was successfully deleted will be returned.

**Failure**

`(object) Error`

#### Update a user's field

`POST users/{id}/meta/{key}/`

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user.

The `{key}` variable is supposed to be name of the field to update. See the Update Current User page for passible values.

##### Parameters

See the Update Current User page.

##### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

#### Update a user's password

`POST users/{id}/meta/password/`

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user.

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| value | String | No | `'myVeryComplexNewPassword'` | New password. Must meet the same requirements as during registration. |

##### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

#### Deactivate a user

`POST users/{id}/meta/deactivated/`

> Attention: The administration user cannot be deactivated.

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user.

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| cause | String | Yes | `'Violates the Terms and Conditions.'` | Reason for deactivation. |
| closing | Integer | Yes | `123456789` | Expiration time. If the time is set before the current time, deactivation will not take effect. |

##### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

#### Cancel deactivation for a user

`DELETE users/{id}/meta/deactivated/`

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user.

##### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

#### Block a user

`POST users/{id}/meta/blocked/`

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user.

##### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| cause | String | Yes | `'Publishes advertisements.'` | Reason for blocking. |
| closing | Integer | Yes | `123456789` | Expiration time. If the time is set before the current time, blocking will not take effect. |

##### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

#### Cancel blocking for a user

`DELETE users/{id}/meta/blocked/`

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user.

##### Response

**Success**

`(object) User`

**Failure**

`(object) Error`

#### Make a user follow another

`POST users/{id}/relationship/`

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user.

##### Parameters

See the User Relationships page.

#### Make a user unfollow another

`DELETE users/{id}/relationship/`

##### Interpolation

The `{id}` variable is supposed to be numeric ID of a specific user.

##### Parameters

See the User Relationships page.

#### Retrieve fields of a settings page

`GET settings/{page}/`

##### Interpolation

The `{page}` variable is supposed to be identifier of a subpage under **Settings**.

##### Response

```
{
  // Page title.
  title: 'Basic Settings',

  // Single-line page description in HTML. Optional.
  description: 'This page includes <strong>basic</strong> settings for this site.',

  // Groups of settings.
  groups: [
    // First group.
    {
      // Group title.
      title: 'Metadata',

      // Single-line group description in HTML. Optional.
      description: '<strong>Metadata</strong> of this site.',

      // Setting fields.
      fields: {
        // First field (called `name`) in the group.
        name: {
          // Field label.
          label: 'Website title',

          // Single-line field description in HTML. Optional.
          description: 'Website title. Shown on the <strong>browser tab</strong>.',

          // Placeholder text. Usually used to fill the `placeholder` HTML attribute. Optional.
          placeholder: 'Cannot be empty.',

          // Field type. See the following section for details.
          type: 'text',

          // Current field. If not set, `NULL` will be provided. See the following section for details.
          value: 'UOPF'
        },

        // Second field (called `message`) in the group.
        message: {
          title: 'Website message',
          description: 'A short message displayed on the website.',
          type: 'textarea',
          value: '<p>An eye-catching <strong>message</strong> shown on the website.</p>'
        },

        // Additional fields may be included...
        ...
      }
    },

    // Second group.
    {
      title: 'Maintenance',
      fields: { ... }
    },

    // Additional groups may be included...
    ...
  ]
}
```

***Field types***

| Name | Type | Placeholder-supported | Example | Description |
| - | - | - | - | - |
| text | String | Yes | `'UOPF'` | A single-line text box. |
| password | String | No | `'lettersAndNumbers'` | A password input field. |
| integer | Integer | Yes | `12` | A text box that accepts only integer values. |
| textarea | String | Yes | `'A large amount of text.'` | A multi-line text box. |
| switch | Boolean | No | `FALSE` | A binary toggle (typically implemented as a checkbox). |

> Attention: “Supports Placeholder” indicates whether the field type supports the placeholder HTML attribute.

#### Save fields of a settings page

`POST settings/{page}/`

##### Interpolation

The `{page}` variable is supposed to be identifier of a subpage under **Settings**.

##### Parameters

All fields should be submitted as an object. For example:

```
{
  name: 'New Website Title',
  message: 'New website message.',
  address: 'https://uopf.example.com/'
}
```

##### Response

**Success**

Returns the same structure as the `GET settings/{page}/` endpoint.

**Failure**

`(object) Error`

> Attention: All fields are saved atomically. Either all changes succeed, or none are applied.

### Changed data structures

#### Image

```
Image = {
  // Shared fields are omitted.
  ...,

  // Post or comment associated with the image. Provided only if this image is associated with a post or comment.
  item: 12 // Embeddable as `(object) Post` or `(object) Comment`.
}
```

#### Post

- Deleted posts contain the same fields as published posts, except their `status` field is set to `'trashed'`.

#### Comment

- Blocked comments contain the same fields as published comments, except their `status` field is set to `'blocked'`.
- Deleted comments that are not displayed on the frontend may still be retrieved. These comments contain the same fields as published comments, except their `status` field is set to `'trashed'`.

#### User

If the `relationshipWith` parameter is provided in the `GET users/` request, the retrieved users may additionally include relationship-related fields:

```
User = {
  // Shared fields are omitted.
  ...,

  // If this user follows the user of `relationshipWith`, the relevant relationship will be provided here.
  following: 14, // Embeddable as `(object) Relationship`.

  // If the user of `relationshipWith` follows this user, the relevant relationship will be provided here.
  followedBy: 3, // Embeddable as `(object) Relationship`.
}
```

### Additional data structures

#### Topic

This structure represents a topic.

```
Topic = {
  id: 12,
  title: 'StudyWithMe',
  time: 123456789, // Time when the topic was created.
  modified: 123456789, // Last time when the topic was updated.
  posts: 332, // Number of posts under the topic

  // Post or comment that initially created the topic.
  createdAt: 22 // Embeddable as `(object) Post` or `(object) Comment`.
}
```

#### Report

This structure represents a report.

```
Report = {
  id: 44,
  type: 'report',
  time: 123456789, // Time when the report was created.
  status: 'review', // Current status of the report.
  cause: 'The contents of this post violates one of the community rules.', // Reason for reporting.

  // User who submitted the report.
  user: 12, // Embeddable as `(object) User`.

  // Post or comment that the report concerns.
  item: 12 // Embeddable as `(object) Post` or `(object) Comment`.
}
```

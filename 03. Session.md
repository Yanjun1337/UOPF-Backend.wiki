This page describes endpoints that are related to user session.

## Get current session

`GET session/ `

### Response

```
{
  frontend: 'https://uopf.example/', // URL of the frontend, with a trailing slash.
  backend: 'https://api.uopf.example/', // URL of the backend, with a trailing slash.

  name: 'UOPF', // Website title.
  message: '<p>An eye-catching <strong>message</strong> shown on the website.</p>',

  // URLs of social media. Each one is optional.
  socialMedia: {
    // Pacific Official.
    pacificOfficial: 'https://www.example.com/xxxxxxx/',

    // Instagram.
    instagram: 'https://www.example.com/xxxxxxx/',

    // Twitter/X.
    twitter: 'https://www.example.com/xxxxxxx/'
  },

  // The currently logged-in user. Present only when a user is logged in.
  user: (object) User
}
```

## Sign in

`POST session/`

### Parameters

| Key | Type | Required | Example | Note |
| - | - | - | - | - |
| email | String | No | `'admin@example.com'` | User email. |
| username | String | No | `'user-name'` | Username. |
| account | String | No | `'anything'` | Automatically detects whether it is an email or username. |
| password | String | Yes | `'ThisIsMyPassword'` | User password. |
| remember | Boolean | No | `FALSE` | Whether to remember the user. Defaults to `FALSE`. |
| captcha | Object | Yes | `{ flag: 'xxx', ... }` | Captcha object. See the 'Captcha' page. |

**One of `email`, `username` or `account` must be provided.**

### Response

**Success**

`(object) User`

The response includes the HTTP header `X-API-Token`, which contains the session token.

**Failure**

`(object) Error`

If the error is related to a specific field, the `Error` object includes a `field` key indicating the cause. Possible values are `account`, `email`, `username`, or `password`.
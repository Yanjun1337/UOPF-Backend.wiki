This page describes endpoints that are used to retrieve the titles and contents of static pages.

## Get Privacy Policy page

`GET pages/privacy/`

### Response

```
{
  title: 'Privacy Policy', // Page title. Plain text.
  contents: '<h2>Overview</h2><p>In the Privacy Policy, we explain how we collect, use, share, retain and transfer information...</p>' // Page contents. HTML.
}
```

## Get Contacts page

`GET pages/contacts/`

### Response

```
{
  title: 'Contacts', // Page title. Plain text.
  contents: '<p>...</p>' // Page contents. HTML.
}
```

## Get Terms and Conditions page

`GET pages/terms-and-conditions/`

### Response

```
{
  title: 'Terms and Conditions', // Page title. Plain text.
  contents: '<p>...</p>' // Page contents. HTML.
}
```

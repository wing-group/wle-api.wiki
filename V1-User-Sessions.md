# V1 User Sessions
Documentation for the endpoints pertaining to User Sessions

***

## Register
Registers a new user

### Endpoint
`POST [base]/v1/register`

### Parameters
| Parameter                  | Intent                                    | Constraints                                      | Required?    |
|----------------------------|-------------------------------------------|--------------------------------------------------|--------------|
| user.email                 | Login info                                | **Unique**<br>Matches email regex                | **Required** |
| user.password              | Login info                                | Length of 8 to 72 characters (inclusive)         | **Required** |
| user.password_confirmation | Login info                                | Same as password                                 | **Required** |
| user.display               | Personal display name                     |                                                  | *Optional*   |
| user.default_version       | Default bible version for verse retrieval | `"esv"`, `"kjv"`, `"nkjv"`, `"niv"`, or `"nasb"` | *Optional*   |

### Examples
**Ex.1 POST Body**
```
{
  "user": {
    "email": "standardtest@nullmailer.com",
    "password": "asdfasdf",
    "password_confirmation": "asdfasdf",
    "display": "Bible Guy",
    "default_version": "niv"
  }
}
```
**Ex.1 Response**
```
{
  "status": 201,
  "body": {
    "logged_in": true,
    "user": {
      "id": 6,
      "email": "hi@nullmailer.com",
      "display": "Bible Guy",
      "access_level": "standard",
      "default_version": "niv"
      }
  },
  "message": "Registered"
}
```

**Ex.2 POST Body**
```
{
  "user": {
    "email": "heythere@nullmailer.com",
    "password": "asdfasdf",
    "password_confirmation": "asdfasdf"
  }
}
```
**Ex.2 Response**
```
{
  "status": 201,
  "body": {
    "logged_in": true,
    "user": {
      "id": 7,
      "email": "heythere@nullmailer.com",
      "display": null,
      "access_level": "standard",
      "default_version": "esv"
      }
  },
  "message": "Registered"
}
```

**Ex.3 POST Body**
```
{
  "user": {
    "email": "foundertest@nullmailer.com",
    "password": "asdfasdf",
    "password_confirmation": "asdfasdf",
    "display": "Founder Test :)"
  }
}
```
**Ex.3 Response**
```
{
  "status": 201,
  "body": {
    "logged_in": true,
    "user": {
      "id": 8,
      "email": "foundertest@nullmailer.com",
      "display": "Founder Test :)",
      "access_level": "founder",
      "default_version": "esv"
    }
  },
  "message": "Registered"
}
```
*Notable: `foundertest@nullmailer.com` is on the founder whitelist, so it is registered with founder access*

***

## Login
Login an existing user

### Endpoint
`POST [base]/v1/login`

### Parameters
| Parameter                  | Intent                                    | Constraints                                      | Required?    |
|----------------------------|-------------------------------------------|--------------------------------------------------|--------------|
| user.email                 | Login info                                | **Unique**<br>Matches email regex                | **Required** |
| user.password              | Login info                                | Length of 8 to 72 characters (inclusive)         | **Required** |

### Examples
**Ex.1 POST Body**
```
{
  "user": {
    "email": "already-exists@nullmailer.com",
    "password": "asdfasdf"
  }
}
```
**Ex.1 Response**
```
{
  "status": 201,
  "body": {
    "logged_in": true,
    "user": {
      "id": 9,
      "email": "already-exists@nullmailer.com",
      "display": null,
      "access_level": "standard",
      "default_version": "esv"
    }
  },
  "message": "Logged in"
}
```

**Ex.2 POST Body**
```
{
  "user": {
    "email": "not-registered@nullmailer.com",
    "password": "asdfasdf"
  }
}
```
**Ex.2 Response**
```
{
  "status": 401,
  "message": "Unauthorized"
}
```

***

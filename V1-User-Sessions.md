# V1 User Sessions
Documentation for the endpoints pertaining to User Sessions

***

## Register
Registers a new user and logs them in. More specifically, this creates and persists a new user according to the provided information, and then it creates a new session for the user which is tied to the client that made the request.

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
    "email": "hi@nullmailer.com",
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
*Notable: `foundertest@nullmailer.com` is on the founder whitelist, so it is registered with founder access. *


***

## Login
Logs in an existing user. More specifically, this creates a session for the provided user which is tied to the client that made the request.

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

## Logout
Logs out the currently logged in user. More specifically, if there is currently a session associated with the client making the request, this deletes that session.

### Endpoint
`DELETE [base]/v1/logout`

### Example Response
```
{
  "status": 200,
  "message": "Logged out"
}
```

***

## Logged In
Checks if a user is currently logged in. More specifically, this checks if there an active session associated with the client making the requests.

### Endpoint
`GET [base]/v1/logged_in`

### Example Responses
**Ex.1 Response**
```
{
  "status": 200,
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

**Ex.2 Response**
```
{
  "status": 200,
  "body": {
    "logged_in": false
  },
  "message": "Not logged in"
}
```
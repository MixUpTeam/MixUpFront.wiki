Paths in this section have no `api/v1` namespace

**Registration**

POST /users.json 

**Connection**

POST /users/sign_in.json 

they both share the same body structure
```
{
  "user": {
    "email":"some_email_address@somewhere.com",
    "password": "some_password"
  }
}
```
and share the same response structure

```
{
  "id": 13,
  "email": "test_for_wiki@yopmail.com",
  "created_at": "2020-06-23T10:37:26.709Z",
  "updated_at": "2020-06-23T10:37:26.709Z"
}
```
the token is in the header

* * *
Disconnection

DELETE /users/sign_out.json

no request body expected,

no response body, status 204
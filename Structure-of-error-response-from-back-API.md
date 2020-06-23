```
{
   status: "error",
   messages: [
     "first message in string",
     "second message in string",
     ...
   ]
}
```

general messages include

1. for 404: `The record you ask for does not exist`.
2. for 401: `You have no access to this content or action.`
3. for model validation errors, the hash is mapped to an array of capitalized strings

* * *
Sign up error example
```
{
  "errors": {
    "email": [
      "can't be blank"
    ],
    "password": [
      "can't be blank"
    ]
  }
}
```
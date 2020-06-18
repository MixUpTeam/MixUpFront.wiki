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
3. for model validation errors, please do map the hash to an array of capitalized strings
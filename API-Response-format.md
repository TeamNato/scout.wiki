Follow this format:
```
{
  "error": {
    "type": string,
    "message": string
  },
  "data": {
    ... 
  },
  "pagination": {
    "prevURL": string,
    "nextURL": string
  }
}
```

- `error == nil`: that means the request has succeeded
- `data` can be an object or array of objects
- `pagination` field is optional, only available when requesting list of results
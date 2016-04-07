# API Response format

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
- `pagination` field is optional, only available when requesting list of results
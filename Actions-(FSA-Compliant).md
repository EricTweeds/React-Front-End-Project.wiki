# Format
```
{
  type: <CONTAINER_NAME>_<ACTION_TYPE>,
  meta: { authorization: true } (if required),
  error: true, (if action type is an error),
  payload: {
    id,
    data
  }
} 
```







[FSA Compliant](https://github.com/acdlite/flux-standard-action)
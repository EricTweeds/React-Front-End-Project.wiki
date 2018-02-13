# Action Format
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

***


# Tests
Each functional file should have a respective test file
```
├── container
│    ├── tests
│    │   └── index.test.js
│    │   └── actions.test.js
│    ├── index.js
│    ├── actions.js
│    ├── messages.js
│    └── styles.css
└── index.js
```
To run tests `npm test <path>` 

To check test coverage `npm test <path> -- --coverage`
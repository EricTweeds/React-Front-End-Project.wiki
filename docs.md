# Building Application for the first time

Clone repository to a local directory `git clone <ssh url>`

run `npm install`

If there is an error about Python version, run `npm install --python=python2.7`

run `npm start` and go to `localhost:8080` in your browser

**GC Login:**

user: `info@bespokemetrics.com`

password: `P@ssword1`

**Sub Login:**

user: `bobross@electricpaintings.com`

password: `P@ssword1`

**To register a new sub:**

`localhost:8080/register` (ensure you're on the staging API)

***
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
# ESLINT
- style guide used in compass-web-app, [docs](https://eslint.org/), settings can be found in `.eslintrc.js` file (or `package.json` if that got updated)

To test if the files follow ESLint guide: `npm run lint`

if using Visual Studio Code the plugin, ESLint by Dirk Baeumer, works well.

Also add the following to your `user settings` file
```
{
    "editor.tabSize": 2,
    "eslint.autoFixOnSave": true
}
```
Add this comment before a line for it to be ignored by ESLint (check with supervisor first)

`// eslint-disable-next-line react/display-name`

## import order
- imports must occur at the top of the page
- all imports must be used
- order is: external packages, alias imports, from parent directory, from sibling directory, from same directory

## Prettier
- Include semi-colons at the end of lines
- No useless whitespaces
- blank line at the end of a file
- the `eslint.autoFixOnSave` property on VSCode will automatically apply these rules on save

***
# Alias
Compass-web-app is set up with aliases for all top level files in `src/`

**components**: `import Icon from '../../../components/Icons'` => `import Icon from 'components/Icons'`*

**features**: `import Auth from '../../../features/Auth'` => `import Auth from 'features/Auth'` 

**configs**: `import base from '../../../configs/base'` => `import base from 'configs/base'` 

**helpers**: `import form from '../../../helpers/form'` => `import form from 'helpers/form'`

**pages**: `import views from '../../../pages/views'` => `import views from 'pages/views'` 
 

`*` only for top level components, does not work for components within other folders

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
To run tests `npm test [path]` 

Also useful for debugging tests: `npm test -- --watch` will check status of tests on every save

To check test coverage `npm test [path] -- --coverage`

```
|  % Stmts | % Branch |  % Funcs |  % Lines |Uncovered Lines |
|----------|----------|----------|----------|----------------|
|      100 |      100 |      100 |      100 |          42, 56|
```
`Branch` - missing Branch refers to a potential outcome of the code not being tested, most likely an if statement

`Funcs` - missing Funcs refers to a function that has not been tested

`Uncovered Lines` - Lines in the file that are missing test cases

## Test functions

`describe`- defines a test suite, a series of tests all on the same function

```
describe('<function being tested>', () => {
  /It functions go here
});
```

`it` - describes an individual test that covers a single functionality

```
it('should <expected functionality>', () => {
  //test goes here
});
```

`beforeEach` - anything inside here gets called before each individual test in a test suite is ran, useful for setting props

```
let props;
beforeEach(() => {
  props = {
     data: 'data'
  };
});
```
## Useful Functions

[Enzyme](http://airbnb.io/enzyme/docs/api/)

`shallow` - surface renders an element, does not fully render components called within element

`mount` - renders the entire element and all of its children

[Jest](https://facebook.github.io/jest/docs/en/api.html)

A good method for checking if an element is rendered

`expect(renderedComponent.find('<id/class/tag>').length).toEqual(1)`

You can use a spy to check if an action is called

```
const spy = jest.spyOn(props, '<action>')
//define renderedComponent
renderedComponent.instance().<class function>();
expect(spy).toHaveBeenCalled();
```

Check if the correct value was loaded in an element

`expect(renderedComponent.find('<element>').at(0).contains(<value>)).toEqual(true);`

### Mocking an import
- This is useful when the results of a test depend on an imported function that needs variables that are calculated outside the scope of the test. 
- Must be executed at the top of the test file, immediatly after the import statements
- example: mocking a redux-forms selector

```
jest.mock('redux-form/immutable', () => ({
  formValueSelector: jest.fn(() => jest.fn((state, data) => state[data]))
}));
```

mocks:

```
import { formValueSelector } from 'redux-form/immutable';
```

Make sure to unMock the function after the test:
```
  describe('test suite', () => {
    afterAll(() => {
      jest.unmock('redux-form/immutable');
    });
    it('should test') {
      ...
    }
  }
```
* `afterAll()` is called after all the `it` functions are ran

***
# Messages

- To allow for multiple languages, all strings used on Compass must inserted using FormattedMessage from react-intl

- The messages are saved in a file called `messages.js`

- each message has an id based on its location and what it represents

- there is also a default message which will be the message in English

- `npm run extract-intl` will export the default message to `en.json` and an empty string to the id in `fr.json`

- Ask our translator for the translation and then enter it into `fr.json`

- To quickly find untranslated messages search `""` in `fr.json` 

- If strings do not update after being changed, delete from json and run `npm run extract-intl` again

***
# Cross Browser Support
- Usefull reference: [CanIUse](https://caniuse.com/#) 

## Browser to Support
- Chrome
- FireFox
- Internet Explorer 11+ (if on linux need to use a virtual box)
- Microsoft Edge (if on linux need to use a virtual box)
- Safari

## CSS Properties to Avoid
- `font-weight` Use multiples of 100, anything else won't work on IE
- Avoid using flex-box and html tables together
- `position: sticky` does not work on IE
- `calc` will equate different on IE if using a percentage
- GridBox is partially supported, can only use:

![gridbox](./gridbox.png  "gridbox")

***

# Location Service
`GET <url>/locations`

or

`GET <url>/locations/<country_abbrev>`

To change the language the locale must be sent in the header:
```
  const options = {
    method: 'GET',
    headers: new Headers({
      'Content-Language': locale
    })
  };
```

structure sent from BE:
```
[
 {
  country: 'Canada',
  country_abbrev: 'CA',
  prov_states: [
   {
    prov_state: 'Alberta',
    prov_state_abbrev: 'AB'
   }, ...
  ]
 },
 {
  country: 'United States of America',
  country_abbrev: 'US',
  prov_states: [
   {
    prov_state: 'Alabama',
    prov_state_abbrev: 'AL'
   }, ...
  ]
 }, ...
]
```

structure saved in Redux store:
```
{
 CA: {
  country: 'Canada',
  divisions: {
   AB: 'Alberta',
   ...
  }
 },
 US: {
  country: 'United States of America',
  divisions: {
   AL: 'Alabama',
   ...
  }
 }, ...
}
```

# Question Form
Question layout is derived from the schema, which is sent by the back-end

The values inputed are saved in objects in data based on the question name


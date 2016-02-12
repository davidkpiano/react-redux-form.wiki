# Validation

Validation in RRF occurs as the result of dispatching a single action: `actions.setValidity(model, validity)`. That action updates the form validity and error state of your model, and allows you to:

- validate any part of the model state (however deep),
- validate any key on that model (such as `{ required: true, length: false }`)
- call validation only when the model has been updated.

## Simple Validation

Suppose you are validating `'user.email'`. At any point, you can dispatch `actions.setValidity()` to set the validity of that model on your form state:

```js
import { actions } from 'react-redux-form';

function emailIsValid(email) {
  // terrible validation, I know
  return email && email.length > 0;
}

// in the connected component's render() method...
const { dispatch, user } = this.props;

return
<input type="text"
  onChange={(e) => dispatch(actions.change('user.email', e))}
  onBlur={() => dispatch(actions.setValidity('user.email', emailIsValid(user.email)))}
/>
```

## Multiple Validation Keys

You can also get more granular with validation by returning an object with validation keys. The API is the same -- this time, we'll use the excellent [validator](https://www.npmjs.com/package/validator) library to help us.

**Note:** React Redux Form can work with any validator function library!

```js
import { actions } from 'react-redux-form';
import validator from 'validator';

// wherever validation is occurring:
dispatch(actions.setValidity('user.email', {
  required: user.email && user.email.length,
  valid: validator.isEmail(user.email)
});
```

## Updated Form State

Here's what happens when you set the validity of a model, via `dispatch(actions.setValidity(model, validity))`:

- The `.errors` property of the model field is set:
  - if `validity` is boolean, `.errors = !validity`. If valid, `.errors = false`, and vice-versa.
  - if `validity` is an object, `.errors` is set to the opposite of each validation key (example below)
- The `.valid` property of the model field is set:
  - `.valid = true` if the validity is truthy or if each validation key value is truthy
  - `.valid = false` if the validity is falsey or if any validation key is falsey
- The `.valid` property of the entire form is set:
  - `.valid = true` if every field in the form so far is valid
  - `.valid = false` if any field in the form is invalid

Here's an example:

```js
import { actions, getField } from 'react-redux-form';

// wherever validation occurs...
const { userForm, dispatch } = this.props;

dispatch(actions.setValidity('user.email', {
  required: true,
  valid: false
}); // user entered email but email is invalid

getField(userForm, 'email').valid;
// => false

getField(userForm, 'email').errors;
// => { required: false, valid: true }

userForm.valid;
// => false
```
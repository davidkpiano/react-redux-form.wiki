## Comparison to [Redux-Form](https://github.com/erikras/redux-form)

### Redux-Form: Initial Setup

**1. Integrating into Redux**

```js
import {createStore, combineReducers} from 'redux';
import {reducer as formReducer} from 'redux-form';

const reducers = {
  // ... your other reducers here ...
  form: formReducer
};
const reducer = combineReducers(reducers);
const store = createStore(reducer);
```

**2. Integrating into React**

```js
import React from 'react';
import {reduxForm} from 'redux-form';

class ContactForm extends React.Component {
  render() {
    const {fields: {firstName, lastName, email}, handleSubmit} = this.props;
    return (
      <form onSubmit={handleSubmit}>
        <div>
          <label>First Name</label>
          <input type="text" placeholder="First Name" {...firstName}/>
        </div>
        <div>
          <label>Last Name</label>
          <input type="text" placeholder="Last Name" {...lastName}/>
        </div>
        <div>
          <label>Email</label>
          <input type="email" placeholder="Email" {...email}/>
        </div>
        <button type="submit">Submit</button>
      </form>
    );
  }
}

ContactForm = reduxForm({
  form: 'contact',                           // a unique name for this form
  fields: ['firstName', 'lastName', 'email'] // all the fields in your form
})(ContactForm);

export default ContactForm;
```

***

### React-Redux-Form: Initial Setup

**1. Integrating into Redux**

```js
import {createStore, combineReducers, applyMiddleware} from 'redux';
import {createModelReducer, createFormReducer} from 'react-redux-form';
import thunk from 'redux-thunk';

const reducers = {
  user: createModelReducer('user'),
  userForm: createFormReducer('userForm'),
  login: createModelReducer('login'),
  loginForm: createModelReducer('loginForm'),
  // ...
};
const reducer = combineReducers(reducers);
const store = applyMiddleware(thunk)(createStore)(reducer);
```

**2. Integrating into React**
```js
import React from 'react';
import { Field } from 'react-redux-form';
import { connect } from 'react-redux'; // not always necessary

class ContactForm extends React.Component {
  render() {
    const { user } = this.props; // only if needed elsewhere

    return (
      <form>
        <Field model="user.firstName">
          <label>First Name</label>
          <input type="text" placeholder="First Name" />
        </Field>
        <Field model="user.lastName">
          <label>Last Name</label>
          <input type="text" placeholder="Last Name" />
        </Field>
        <Field model="user.email">
          <label>Email</label>
          <input type="email" placeholder="Email" />
        </Field>
        <button type="submit">Submit</button>
      </form>
    );
  }
}

const selector = ({ user }) => ({ user });

export default connect(selector)(ContactForm);
```

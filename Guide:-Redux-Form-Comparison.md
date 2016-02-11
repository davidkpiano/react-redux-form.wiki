## Comparison to [Redux-Form](https://github.com/erikras/redux-form)

### Integrating into Redux

**Redux-Form:**

- A single `formReducer` is provided, where you are expected to keep the entire form state.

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

**React-Redux-Form:**

- Reducers are separated into "model reducers" and "form reducers".
- Multiple model/form reducers can be present in the store.
- For any model action besides `change` and `reset`, [redux-thunk middleware](https://github.com/gaearon/redux-thunk) is required.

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

### Integrating into React
**Redux-Form:**

- The `reduxForm()` component decorator is used to hydrate the `props` with the field components and various functions that can be performed on the form.
- Fields are made by adding props to existing controls via the `{...spread}` operator.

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

**React-Redux-Form:**

- The `<Field model="..." />` component is used to map actions and props to child controls inside the Field.
- The `props` on the form are irrelevant - they are hydrated the same as any normal `connect()`ed component.
- If props from the Redux state aren't needed, the form component doesn't even have to be `connect()`ed.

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

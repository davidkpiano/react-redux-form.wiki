## Comparison to [Redux-Form](https://github.com/erikras/redux-form)

### Summary
Redux Form and React Redux Form both operate on similar principles: attaching bound, connected actions to props that are passed into form controls. Redux Form is great for forms that have a straightforward workflow and align with the examples shown in [the documentation](http://erikras.github.io/redux-form), and works well for combining model and form state, whereas React Redux Form is great for forms with complex behavior, deep models, and custom reducers, with separation of model and form state.

**Redux Form** answers the question, "How can I accomplish this form/field behavior in the API?", and **React Redux Form** answers the question, "How can the API help me accomplish this form/field behavior in vanilla Redux?"

### Main Differences
- **Redux Form** primarily consists of two things: a single form reducer and a component decorator.
- **React Redux Form** is a collection of model/form reducer _creators_ and model/form action creators (and action thunk creators).
- **Redux Form** nests model state inside the form state, and model values are accessible via `fields.<model>.value`.
- **React Redux Form** separates model and form state, allowing full ownership of the model separate from form and enabling existing reducers to be used.
- **Redux Form** connects controls by attaching bound actions to the control props via the `{...spread}` operator.
- **React Redux Form** connects controls with a higher-order `<Field model="...">` component, or manually:
  - `<input onChange={(e) => dispatch(actions.change('my.model', e))} />`
- **Redux Form** validation is configured from the component decorator as a single function.
- **React Redux Form** validation is handled through the `setValidity(model, validity)` action, and can be configured to validate per key for a model, such as `setValidity('my.model', { required: true, length: false })`
- **Redux Form** submission is handled via the provided `handleSubmit()` prop function passed in through the decorated component, with a callback (that might return a promise) passed in to `handleSubmit()`.
- **React Redux Form** submission is unopinionated, as you can grab the plain model from the connected form's props and handle submission however you want. A few helper actions are provided that updates the form state:
  - `setValidity` and `asyncSetValidity`
  - `setPending`
  - `setSubmitted`
- **Redux Form** works with React Native. For 3rd-party components that have custom `on<Event>` props, you must map the bound field actions to each event.
- **React Redux Form** provides `createFieldClass(...)` to create custom `<Field />` components to map props to React Native and 3rd-party components.
- **Redux Form** model shape must be declared in the component decorator.
- **React Redux Form** works with any model shape, even if it's dynamic, and can operate on any part of the state, even in reducers that are deeply nested in the state.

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
- The `props` on the parent component are irrelevant - they are hydrated the same as any normal `connect()`ed component, if connected via `react-redux`.
- If props from the Redux state aren't needed, the form component does not have to be `connect()`ed.

```js
import React from 'react';
import { Field } from 'react-redux-form';

class ContactForm extends React.Component {
  render() {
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

export default ContactForm;
```
## Initialization

**Redux Form**
```js
import React, { Component } from 'react';
import { Field, reduxForm } from 'redux-form';

class ContactForm extends Component {
  render() {
    const { handleSubmit } = this.props;
    return (
      <form onSubmit={handleSubmit}>
        <div>
          <label>First Name</label>
          <Field name="firstName" component={React.DOM.input} type="text"/>
        </div>
        <div>
          <label>Last Name</label>
          <Field name="lastName" component={React.DOM.input} type="text"/>
        </div>
        <div>
          <label>Email</label>
          <Field name="email" component={React.DOM.input} type="email"/>
        </div>
        <button type="submit">Submit</button>
      </form>
    );
  }
}

// Decorate the form component
ContactForm = reduxForm({
  form: 'contact' // a unique name for this form
})(ContactForm);

export default ContactForm;
```

**RRF**
```js
import React, { Component } from 'react';
import { Control, Form } from 'react-redux-form';

class ContactForm extends Component {
  render() {
    return (
      <Form model="contact" onSubmit={this.handleSubmit}>
        <div>
          <label>First Name</label>
          <Control.text model="contact.firstName" />
        </div>
        <div>
          <label>Last Name</label>
          <Control.text model="contact.lastName" />
        </div>
        <div>
          <label>Email</label>
          <Control.text type="email" model="contact.email" />
        </div>
      </Form>
    );
  }
}

export default ContactForm;
```

## Simple Form
**Redux Form**
```js
import React from 'react'
import { Field, reduxForm } from 'redux-form'

const SimpleForm = (props) => {
  const { handleSubmit, pristine, reset, submitting } = props
  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>First Name</label>
        <div>
          <Field name="firstName" component="input" type="text" placeholder="First Name"/>
        </div>
      </div>
      <div>
        <label>Last Name</label>
        <div>
          <Field name="lastName" component="input" type="text" placeholder="Last Name"/>
        </div>
      </div>
      <div>
        <label>Email</label>
        <div>
          <Field name="email" component="input" type="email" placeholder="Email"/>
        </div>
      </div>
      <div>
        <label>Sex</label>
        <div>
          <label><Field name="sex" component="input" type="radio" value="male"/> Male</label>
          <label><Field name="sex" component="input" type="radio" value="female"/> Female</label>
        </div>
      </div>
      <div>
        <label>Favorite Color</label>
        <div>
          <Field name="favoriteColor" component="select">
            <option></option>
            <option value="ff0000">Red</option>
            <option value="00ff00">Green</option>
            <option value="0000ff">Blue</option>
          </Field>
        </div>
      </div>
      <div>
        <label htmlFor="employed">Employed</label>
        <div>
          <Field name="employed" id="employed" component="input" type="checkbox"/>
        </div>
      </div>
      <div>
        <label>Notes</label>
        <div>
          <Field name="notes" component="textarea"/>
        </div>
      </div>
      <div>
        <button type="submit" disabled={pristine || submitting}>Submit</button>
        <button type="button" disabled={pristine || submitting} onClick={reset}>Clear Values</button>
      </div>
    </form>
  )
}

export default reduxForm({
  form: 'simple'  // a unique identifier for this form
})(SimpleForm)
```

**RRF**
```js
import React from 'react'
import { Field, Control, Form, selectForm } from 'react-redux-form'

function handleSubmit(values) { /* ... */ }

const SimpleForm = (props) => {
  const { form } = props;
  return (
    <Form model="contact" onSubmit={handleSubmit}>
      <div>
        <label>First Name</label>
        <div>
          <Control.text model="contact.firstName" placeholder="First Name"/>
        </div>
      </div>
      <div>
        <label>Last Name</label>
        <div>
          <Control.text name="contact.lastName" placeholder="Last Name"/>
        </div>
      </div>
      <div>
        <label>Email</label>
        <div>
          <Control.text name="contact.email" placeholder="Email"/>
        </div>
      </div>
      <div>
        <label>Sex</label>
        <Field model="contact.sex">
          <label><input type="radio" value="male"/> Male</label>
          <label><input type="radio" value="female"/> Female</label>
        </Field>
      </div>
      <div>
        <label>Favorite Color</label>
        <div>
          <Field model="contact.favoriteColor">
            <select>
              <option></option>
              <option value="ff0000">Red</option>
              <option value="00ff00">Green</option>
              <option value="0000ff">Blue</option>
            </select>
          </Field>
        </div>
      </div>
      <div>
        <label htmlFor="contact.employed">Employed</label>
        <div>
          <Control.checkbox model="contact.employed" id="employed" />
        </div>
      </div>
      <div>
        <label>Notes</label>
        <div>
          <Control.textarea model="contact.notes" />
        </div>
      </div>
      <div>
        <button type="submit" disabled={form.pristine || form.pending}>Submit</button>
        <Control.reset disabled={form.pristine || form.pending}>Clear Values</Control>
      </div>
    </Form>
  )
}

const mapStateToProps = ({ contactForm }) => ({ form: selectForm(contactForm) });
export default connect(mapStateToProps)(SimpleForm);
```
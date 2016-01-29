# Utilities

## `getField(form, model)`

Helper function for retrieving the field state of a model from the given form. If the model is not present in the form (yet), `getField()` returns an initial field state.

This allows you to safely query field properties, such as `getField(myForm, 'foo.bar').errors.required` without getting `undefined` errors, which you would get if you queried `myForm.fields['foo.bar'].errors.required` directly (if `foo.bar` doesn't exist).

**Remember:** All fields are under the `.fields` property of a given form and are normalized; e.g. `myForm.fields['foo.bar']`.

```js
// assuming that you have a form model in your state from:
// { myForm: createFormReducer('myForm') }

import { Field, getField } from 'react-redux-form';

**Arguments:**
- `form` - (Object) the form state, as returned from a form reducer
- `model` - (String) the model represented inside the form

// inside your connected component's render() method
let { myForm } = this.props;

<Field model="myForm.foo.bar">
  <input type="text" />
  { getField(myForm, 'foo.bar').focus &&
    <div>You are currently focused on this field!</div>
  }
</Field>
```
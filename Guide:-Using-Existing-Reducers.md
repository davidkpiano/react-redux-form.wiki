# Using Existing Reducers

The `modeled()` reducer enhancer gives you the ability to **use your existing reducers** and update them with model changes in React Redux Form. Here's how it works: say you have an existing reducer:

```js
const initialState = {
  firstName: '',
  lastName: '',
  fullName: ''
};

function myReducer(state = initialState, action) {
  switch (actions.type) {
    case 'GET_FULL_NAME':
      return {
        ...state,
        fullName: `${state.firstName} ${state.lastName}`
      };
    default:
      return state;
  }
}
```

If you want your existing reducer to update to actions such as `actions.change('my.firstName', 'David')`, decorate (wrap) it with the `modeled(reducer, model)` function:

```js
import { modeled } from 'react-redux-form';

const initialState = /* ... */

function myReducer(...) {
  /* ... */
}

// Decorated modeled reducer
const myModeledReducer = modeled(myReducer, 'my');

export default myModeledReducer;
```

Now, you will be able to use your existing reducer as-is, with the addition of it returning the updated state based on RRF model actions such as `actions.change()` and `actions.reset()`:

```js
import { actions } from 'react-redux-form';

let state = { firstName: 'Daniel', lastName: 'Walker' };

let newState = myModeledReducer(state, actions.change('my.firstName', 'Johnnie'));
// => { firstName: 'Johnnie', lastName: 'Walker' }

myModeledReducer(newState, { type: 'GET_FULL_NAME' });
// => { firstName: 'Johnnie', lastName: 'Walker', fullName: 'Johnnie Walker' }
```

Want to know more about reducer enhancers (a.k.a. higher order reducers)? Check out [another example](http://rackt.org/redux/docs/recipes/ImplementingUndoHistory.html) of a higher-order reducer in the Redux ecosystem.
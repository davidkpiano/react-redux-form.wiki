
# Reducer Enhancers

## `modeled(reducer, model)`
Returns a model reducer that keeps all the behavior of the original reducer _after_ passing it through a model reducer, with the specified model. That is, the returned reducer will update the state if given model actions such as `actions.change()` or `actions.reset()`, and then pass the resulting state to the original `reducer`.

**Arguments:**
- `reducer`: (Function) the original reducer to be decorated.
- `model`: (String) the model that the decorated reducer will update

**Example:**
```js
import { modeled } from 'react-redux-form';

import existingReducer from '../path/to/existing-reducer';

export default modeled(existingReducer, 'existing');
```
# Action Thunk Creators
These action creators require [redux-thunk-middleware](https://github.com/gaearon/redux-thunk) to work, as they use thunks to determine the next state.

## `actions.merge(model, values)`
Dispatches a `change` action that merges the `values` into the value specified by the `model`.

**Arguments:**
- `model`: (String) the object model to be updated.
- `values`: (Object | Object[] | Objects...) the values that will be merged into the object represented by the `model`.


## `actions.xor(model, item)`
Dispatches a `change` action that applies an "xor" operation to the array represented by the `model`; that is, it "toggles" an item in an array.
If the model value contains `item`, it will be removed. If the model value doesn't contain `item`, it will be added.

**Arguments:**
- `model`: (String) the array model where the `xor` will be applied.
- `item`: (*) the item to be "toggled" in the model value.


## `actions.push(model, item)`
Dispatches a `change` action that "pushes" the `item` to the array represented by the `model`.

**Arguments:**
- `model`: (String) the array model where the `item` will be pushed.
- `item`: (*) the item to be "pushed" in the model value.


## `actions.toggle(model)`
Dispatches a `change` action that sets the `model` to true if it is falsey, and false if it is truthy.

**Arguments:**
- `model`: (String) the model whose value will be toggled.


## `actions.filter(model, iteratee)`
Dispatches a `change` action that filters the array represented by the `model` through the `iteratee` function. This action works similar to [lodash's `_.filter` method](http://lodash.com/docs#filter).

If no `iteratee` is specified, the identity function is used by default.

**Arguments:**
- `model`: (String) the array model to be filtered.
- `iteratee = identity`: (Function) the filter iteratee function that filters the array represented by the model.


## `actions.map(model, iteratee)`
Dispatches a `change` action that maps the array represented by the `model` through the `iteratee` function. This action works similar to [lodash's `_.map` method](http://lodash.com/docs#map).

If no `iteratee` is specified, the identity function is used by default.

**Arguments:**
- `model`: (String) the array model to be mapped.
- `iteratee = identity`: (Function) the map iteratee function that maps the array represented by the model.


## `actions.remove(model, index)`
Dispatches a `change` action that removes the item at the specified `index` of the array represented by the `model`.
**Arguments:**
- `model`: (String) the array model to be updated.
- `index`: (Number) the index that should be removed from the array.

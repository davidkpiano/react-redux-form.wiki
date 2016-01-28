## Step by Step

This step-by-step guide assumes that you already have a project set up with:

- NPM (with a `package.json` file, though this is optional)
- module importing with Webpack (or another bundler): https://github.com/petehunt/webpack-howto
- ES6 compilation with Babel: http://jamesknelson.com/the-complete-guide-to-es6-with-babel-6/
- Using React with ES6/Babel: http://jamesknelson.com/react-babel-cheatsheet/

Check out the above links if you need any help with those prerequisites.

### 1. Make sure you have the React/Redux dependencies installed.

- `npm install react react-dom --save`
- `npm install redux react-redux --save`

### 2. Install the [redux-thunk](https://github.com/gaearon/redux-thunk) middleware

The `redux-thunk` middleware is useful for determining the proper action to dispatch based on the state, as well as dispatching actions or sequences of actions asynchronously. For many of the utility action creators that React Redux Form provides, `redux-thunk` is necessary.

- `npm install redux-thunk --save`

### 3. :star2: Install [react-redux-form](https://github.com/davidkpiano/react-redux-form)

- `npm install react-redux-form --save`

### 4. Setup your app.

```js
import React from 'react';
import ReactDOM from 'react-dom';

import { Provider } from 'react-redux-router';

// We'll create this in Step 5.
import store from './store.js';

// We'll create this in Step 6.
import UserForm from './components/user-form.js';

class App extends React.Component {
  render() {
    return (
      <Provider store={ store }>
        <UserForm />
      </Provider>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('app'));
```
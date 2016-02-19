# React Native & Custom Components

React Redux Form supports the use of React Native form controls and 3rd-party components. Under the hood, all `<Field>` does is map actions bound to the dispatcher with their appropriate props, such as `actions.blur(...)` for the `onBlur` prop. However, not all form controls have standard event handler props such as `onChange`, `onFocus`, and `onBlur`. Thankfully, with `createFieldClass()`, you can create adapters to map those standard event handlers to the custom event handler props.

## [React Native](http://facebook.github.io/react-native/)

The following React Native form components are fully supported, so you can freely use the following components with `<Field>` from `react-redux-form/lib/native`, without any extra configuration.

- [`DatePickerIOS`](https://facebook.github.io/react-native/docs/datepickerios.html#content)
- [`MapView`](https://facebook.github.io/react-native/docs/mapview.html#content)
- [`Picker`](https://facebook.github.io/react-native/docs/picker.html#content)
- [`PickerIOS`](https://facebook.github.io/react-native/docs/pickerios.html#content)
- [`SegmentedControlIOS`](https://facebook.github.io/react-native/docs/segmentedcontrolios.html#content)
- [`SliderIOS`](https://facebook.github.io/react-native/docs/sliderios.html#content)
- [`Switch`](https://facebook.github.io/react-native/docs/switch.html#content)
- [`TextInput`](https://facebook.github.io/react-native/docs/textinput.html#content)

```js
import { Field } from 'react-redux-form/lib/native';

// in your component's render() method:

// DatePickerIOS*
<Field model="user.date">
  <DatePickerIOS mode="date" />
</Field>

// MapView*
<Field model="user.region" updateOn="blur">
  <MapView />
</Field>

// Picker and PickerIOS
<Field model="user.language">
  <PickerIOS>
    <PickerIOS.Item label="Java" value="Java" />
    <PickerIOS.Item label="JavaScript" value="JavaScript" />
    <PickerIOS.Item label="Haskell" value="Haskell" />
    <PickerIOS.Item label="Scala" value="Scala" />
  </PickerIOS>
</Field>

// SegmentedControlIOS
<Field model="user.choice">
  <SegmentedControlIOS values={['One', 'Two', 'Three']} />
</Field>

// SliderIOS
<Field model="user.slider">
  <SliderIOS step={1} />
</Field>

// Switch*
<Field model="user.switch">
  <Switch value={ user.switch }/>
</Field>

// TextInput
<Field model="user.name">
  <TextInput />
</Field>
```

- For `DatePickerIOS`, you might get `Warning: Failed propType` warnings. This is innocuous and related to [this React issue](https://github.com/facebook/react/issues/4494), and can be safely ignored. The required props are provided in `React.cloneElement()` behind the scenes.
- For best performance in `MapView`, it's recommended to update the value on `blur` by setting `updateOn="blur"`, which maps the `change()` action to `onRegionChangeComplete`.
- The `Switch` component currently requires the `value` prop to be set on the switch. Within a connected component, this is just a matter of setting it to the same value as the `model` value.

To see all the React Native prop mappings, [view the source code](https://github.com/davidkpiano/react-redux-form/blob/master/src/native/index.js).

## Custom Components


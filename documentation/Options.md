Previous: [[Usage]] | Next: [[Styling]]

------

Currently there are five customizable options that can all be set on the queue component. You can see the options with their default values below:

```hbs
{{#notify-queue
  animationLibrary='jQuery'
  classPrefix='notify'
  interval=3000
  customHideMethod=null // overrides animationLibrary
  customShowMethod=null // overrides animationLibrary
}}
```

- [animationLibrary](#animationlibrary)
- [classPrefix](#classprefix)
- [interval](#interval)
- [customShowMethod](#customShowMethod)
- [customHideMethod](#customHideMethod)


## `animationLibrary`

The name of the library you would like to use to animate hiding and showing of messages.

```
{{notify-queue animationLibrary='jQuery'}}
```

Currently supported values are `jQuery`, `velocity`, and `none`.

- If you use `jQuery` you need not do anything.
- If you use `velocity` you will need to include the Velocity.js library in your application. Install it with `bower install --save velocity` and include the main velocity file via your `Brocfile.js`.
- If you use `none` the messages will simply hide and show with no animation

Please note if you set a `customHideMethod` or `customShowMethod` then the value of `animationLibrary` will not take effect.

Property | Value
---------|--------
name     | animationLibrary
type     | String
default  | 'jQuery'


## `classPrefix`

The text to prefix all element classes with. The default value, `notify` result in markup with classes like `.notify`, `.notify-success`, `.notify_message`, `.notify_content`, etc.

```
{{notify-queue classPrefix='notify'}}
```

For example, if you set `classPrefix='alert'`, the element classes will look like `.alert`, `.alert-success`, etc.

For more information on the classes available for styling, please see here.

Property | Value
---------|--------
name     | classPrefix
type     | String
default  | 'notify'


## `interval`

The default length to show each message for.

```
{{notify-queue interval=3000}}
```

This value will be overridden for individual messages if you pass a `duration` option with the call to `this.notify()`. For example:

```
// In the view
this.notify('success', 'Well done!', 5000);
```

```
// The application template
{{notify-queue interval=200}}
```

... In this example the message will show for 5000ms. The individual message always takes precedence over the default properties set on `{{{notify-queue}}`.

Property | Value
---------|--------
name     | interval
type     | Number
default  | 3000


## `customHideMethod`

A method called when a message is supposed to be hidden. This method will be called instead of one of the built in animation methods.

```
// views/example.js
import Em from 'ember';

export default Em.View.extend({
  hideMessage: function(notifyQueueComponent) {
    // Do something. For example:
    notifyQueueComponent.$().fadeIn('fast');
  }
});
```

```
{{notify-queue customHideMethod=view.hideMessage}}
```

Property | Value
---------|--------
name     | customHideMethod
type     | Function
default  | null


## `customShowMethod`

A method called when a message is supposed to be shown. This method will be called instead of one of the built in animation methods.

```
// views/example.js
import Em from 'ember';

export default Em.View.extend({
  showMessage: function(notifyQueueComponent) {
    // Do something. For example:
    notifyQueueComponent.$().fadeIn('fast');
  }
});
```

```
{{notify-queue customShowMethod=view.showMessage}}
```

Property | Value
---------|--------
name     | customShowMethod
type     | Function
default  | null

------

Previous: [[Usage]] | Next: [[Styling]]

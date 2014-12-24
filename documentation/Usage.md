Previous: [[Installation]] | Next: [[Options]]

------

Usage is very easy. Simply add the `{{message-queue}}` component to your application template and you're able to start showing notifications to the user!

- [Templates](#templates)
- [Displaying a message](#displaying-a-message)
- [Static messages](#static-messages)

## Templates

Add the message queue component to your application template:

```hbs
{{!--templates/application.hbs--}}
{{message-queue}}
```

In fact, you can add the queue to any template(s) you like. For example:

```hbs
{{!--templates/example.hbs--}}
{{message-queue}}
```

If you place `{{message-queue}}` in route-specific templates the transitions will be seamless. In other words, messages will continue to show through transitions regardless of which template you put the component in.


## Displaying a message

To display a message you must send it to the message queue. You can easily do this from any route, controller, or view using the following method:

```
this.flashMessage(type, content [, duration]);
```

`message` and `content` are required. Both should be strings. `duation` is an optional, third argument specifying how long the message should be shown for.

If there are no messages in the queue, the queue will automatically display your message. If there are one or more messages already in the queue, the queue will display each method in turn - first in, first out.

Here is an example use case:

```js
// controllers/example-form.js
import Em from 'ember';

export default Em.ObjectController.extend({

  save: function() {
    var _this = this;

    this.get('content').save().then(function() {
      _this.formSubmitted();
    });
  }

  formSubmitted: function() {
    this.flashMessage('success', 'Congratulations! Your changes have been saved');
  }

});
```

By default the message will be shown for 3000ms. You can change the duration the message is shown by passing a third, optional parameter:

```js
// controllers/example-form.js
import Em from 'ember';

export default Em.ObjectController.extend({

  save: function() {
    // Stuff here
  },

  formSubmitted: function() {
    this.flashMessage('success', 'Congratulations! Your changes have been saved', 1000);
  }

});
```

For information on how to change the default message duration, please see the [[options|Options]].


## Static messages

Static messages can be added to your templates using a the `{{flash-message}}` component. A static message is one render directly in your template - **not** via the `{{message-queue}}` component - and must have arguments passed:

```hbs
{{flash-message type='success' content='Congratulations! It worked'}}
```

Message not displayed via the `flashMessage()` method will *not* be timed. The `{{flash-message}}` component will display until you remove it manually. For example, you could use the message component in conjunction with an if statement:

```hbs
{{#if loginError}}
  {{flash-message type='error' content=loginError}}
{{/if}}
```

------

Previous: [[Installation]] | Next: [[Options]]

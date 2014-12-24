# Usage

[[< Installation]] | [[Options >]]

Simply add the notify component to your application template:

```
// templates/application.hbs
{{notify-queue}}
```

You can also add the queue to any route template(s):

```
// templates/example-route.hbs
{{notify}}
```

Then send your message to the notify queue from any route, controller, or view:

```
// controllers/example-form.js
import Em from 'ember';

export default Em.ObjectController.extend({

  formSubmitted: function() {
    this.notify('success', 'Congratulations! Your changes have been saved');
  }

});
```

Done!

By default the message will be shown for 3000ms. You can change the duration the message is shown by passing a third, optional parameter:

```
// controllers/example-form.js
import Em from 'ember';

export default Em.ObjectController.extend({

  formSubmitted: function() {
    this.notify('success', 'Congratulations! Your changes have been saved', 1000);
  }

});
```

For information on how to change the default message duration, please see the [Notify options](TODO).


## Individual messages

Static messages can be added to your templates using a provided component:

```hbs
{{notify-message type='success' content='Congratulations! It worked'}}
```

Message not displayed via the `notify()` method will *not* be timed. The `{{notify-message}}` component will display until you remove it manually. You could use an if statement. For example:

```
{{#if loginError}}
  {{notify-message type='error' content=loginError}}
{{/if}}
```

[[< Installation]] | [[Options >]]

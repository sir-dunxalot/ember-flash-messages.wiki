Actions can be added to any flash message. You can pass the `action` option using `this.flashMessage()` or by setting it on the component.

Let's use an example action called `resolveError`:

```js
this.flashMessage({
  type: 'mistake',
  content: 'Oh no!',
  action: 'resolveError',
});
```

```hbs
{{flash-message type='mistake' content='Oh no!' action='resolveError'}}
```

In either case, it is likely you will have to bubble the action to some higher component, controller, or route. Whilst the flashMessage component will bubble the message as high as it can, the `{{flash-message-queue}}` doesn't know which actions you want to bubble.

So, you have to tell it what to do. To do this, extend the service in your application:

```js
// app/services/flash-message-queue-service.js

import FlashMessageQueueService from 'ember-flash-messages/services/flash-message-queue';

export default FlashMessageQueueService.extend({

  actions: {
    resolveError() { // Or whatever the name of your action is
      this.sendAction();
    }
  }

});
```

Now you can handle the action on the parent component or route:

```js
// app/routes/application.js

export default Ember.Route.extend({

  actions: {
    resolveError(messageClicked) {
      // Do something here
    },
  },

});
```

**Note:** The action will receive the `FlashMessage` object of the message that was clicked.
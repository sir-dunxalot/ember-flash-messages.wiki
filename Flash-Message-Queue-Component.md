Previous: [[Usage]] | Next: [[Flash Message Component]]

------

This addon is built to be very extendible. You can change, add, and overwrite functionality using the [method described in this post](http://discuss.emberjs.com/t/extending-models-from-a-ember-addon/6881). However, some features are customizable out of the box.

## Class Name

You can customize the base class name of the queue component by extending the `message-queue` component in your app's tree:

```js
// app/components/message-queue.js

import FlashMessageQueueComponent from 'ember-flash-messages/components/flash-message-queue';

export default FlashMessageQueueComponent.extend({
  className: 'queue' // String
});
```

## Template

You can easily change the flash message queue's template by overwriting `app-name/templates/components/flash-message-queue.hbs`:

```hbs
{{!-- app/templates/components/flash-message-queue.hbs --}}

Your custom HTMLBars here.
```

You can reference the [original template file here](https://github.com/sir-dunxalot/ember-flash-messages/blob/master/app/templates/components/flash-message-queue.hbs)

------

Previous: [[Usage]] | Next: [[Flash Message Component]]

The service is a singleton that controls the message queue and centralizes all functionality for adding and removing messages from the queue. It also enables you to define multiple queues should the need arise.

## Properties

### Animation Duration

`animationDuration` is the duration of the hide and show animations you use to animate messages (whether JS or CSS animations). This property is added to flash message durations to correctly calculate the time to display messages.

This defaults to 500ms. To change the default, extend the service in your app:

```
// app/services/flash-message-queue.js

import FlashMessageQueueService from 'ember-flash-messages/services/flash-message-queue`;

export default FlashMessageQueueService.extend({
  animationDuration: 1000, // in milliseconds
});
```

### Interval

`interval` is the default duration to show timed messages for. This defaults to 3000ms. To change the default, extend the service in your app:

```
// app/services/flash-message-queue.js

import FlashMessageQueueService from 'ember-flash-messages/services/flash-message-queue`;

export default FlashMessageQueueService.extend({
  interval: 5000, // in milliseconds
});
```

### Content

`content` is an Ember array that contains every message currently visible or waiting to be shown to the user.

### Current Message

`currentMessage` is the timed message currently visible to the user. It will show for the length of it's duration or, if that is not specified, the default message interval.
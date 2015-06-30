Previous: [[Installation]] | Next: [[Flash Message Queue Component]]

------

> Please note: What follows is a walkthrough guide. You'll get a good understanding of the possibilities of this addon by reading through the short walkthrough in order.

Usage is easy. Simply add the `{{flash-message-queue}}` component to your application template and you're able to start showing notifications to the user!

Let's dig in in more detail...

- [Templates](#templates)
- [Displaying a message](#displaying-a-message)
  - [Timed messages](#timed-messages)
  - [Untimed messages](#untimed-messages)
  - [Static messages](#static-messages)

## Templates

Add the flash message queue component to your template. Typically this is best done in the application template:

```hbs
{{!-- app/templates/application.hbs --}}

{{flash-message-queue}}
```

If you place `{{flash-message-queue}}` in route-specific templates the transitions will be seamless. In other words, messages will still continue to show through transitions regardless of which template you put the queue component in.

## Displaying a message

### Timed Messages

Timed messages will display for an interval of time before automatically disappearing.

To display a message you must send it to the message queue using `flashMessage`. The `flashMessage` method is injected onto all routes, component, controllers, and views.

Thus, from any route, controller, or view, you can call:

```js
this.flashMessage(type, content);
```

`type` and `content` are required. Both should be strings.

Other options can be passed to `flashMessage`. If you're passing more than `type` and `content` you must pass all options as an object. Here are the available options:

```js
this.flashMessage({
  action: 'nameOfSomeAction', // String
  content: 'Here is a message', // String
  duration: 2000, // Number in milliseconds
  type: 'success', // String
});
```

`content` and `type` are always required. `duration` is an optional argument specifying how long the message should be shown for. `action` is an optional argument specifying an action that should be sent when the message is clicked. For more information about sending actions, please see the [[actions|Actions]] documentation.

The default duration (a.k.a. the interval) is set on the service. See [[the service|Flash Message Service]] for more information about changing default options.

If there are no messages in the queue, the queue will automatically display your message. If there are one or more messages already in the queue, the queue will display each method in turn - first in, first out.

### Untimed Messages

Untimed messages will display indefinitely until the user clicks the message.

You can display an untimed message by passing a duration of `0`.

```js
this.flashMessage({
  content: 'Here is an untimed message',
  duration: 0, // Number in milliseconds
  type: 'warning',
});
```

Like timed messages, untimed messages display in the `{{flash-message-queue}}` component.

### Static messages

Static messages can be added to your templates using a the `{{flash-message}}` component. A static message is one that renders directly in your template - **not** via the `{{flash-message-queue}}` component or `flashMessage()` method. For example:

```hbs
{{!-- app/templates/some-route.hbs --}}

{{flash-message type='success' content='Congratulations! It worked'}}
```

`type` is always required. `content` is required when the component is used in inline form (as above). Static messages have no durations. They remain visible until the user chooses to close them.

You could use the message component in conjunction with an if statement:

```hbs
{{!-- app/templates/some-route.hbs --}}

{{#if loginError}}
  {{flash-message type='error' content=loginError}}
{{/if}}
```

Static messages can also be used as block components, which accept HTMLBars content:

```hbs
{{!-- app/templates/some-route.hbs --}}

{{#flash-message type='error'}}
  {{#link-to 'index'}}Error! Click here to go home{{/link-to}}
{{/flash-message}}
```

When the flash message is used in block form the `content` property does not take effect.

------

Previous: [[Installation]] | Next: [[Flash Message Queue Component]]

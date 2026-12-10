# Twilio ThingsDB Module (Go)

A ThingsDB module for integrating with Twilio, written in [Go](https://go.dev/). This module allows you to make voice calls and send SMS or WhatsApp messages directly from ThingsDB.

## Installation


> [!NOTE]
> The latest version of this module requires **ThingsDB v1.14.4** or higher. If you are running an older version of ThingsDB, use module version **`v0.1.4`**.


Install the module by running the following command in the `@thingsdb` scope:

```javascript
new_module("twilio", "github.com/thingsdb/module-go-twilio");
```

Optionally, you can install a specific version by appending `@` followed by the release tag (for example, `@v0.1.4`):

```javascript
new_module("twilio", "github.com/thingsdb/module-go-twilio@v0.1.4");
```

## Configuration

The Twilio module requires configuration with the following properties:

| Property | Type | Description |
| :--- | :--- | :--- |
| `TWILIO_ACCOUNT_SID` | `str` (required) | Your Twilio Account SID. Find this in your [Twilio Console](https://console.twilio.com). |
| `TWILIO_AUTH_TOKEN` | `str` (required) | Your Twilio Auth Token. Find this in your [Twilio Console](https://console.twilio.com). |

### Example Configuration

```javascript
set_module_conf("twilio", {
    TWILIO_ACCOUNT_SID: "REPLACE_WITH_ACCOUNT_SID",
    TWILIO_AUTH_TOKEN: "REPLACE_WITH_AUTH_TOKEN",
});
```

## Exposed Functions

| Name | Description |
| :--- | :--- |
| [`call`](#voice-call) | Initiate a voice call. |
| [`message` (SMS)](#sms-message) | Send an SMS message. |
| [`message` (WhatsApp)](#whatsapp-message) | Send a WhatsApp message. |

### Voice Call

Syntax: `call(params)`

#### Arguments

- `params`: _(thing)_ Parameters for the voice call:
  - `body` _(str)_: The text message to be read aloud during the call.
  - `to` _(str)_: The destination phone number in E.164 format (e.g., `+310612345678`).
  - `from` _(str)_: Your Twilio phone number in E.164 format (e.g., `+310687654321`).

#### Example

```javascript
params = {
    body: 'Hello world!',
    to: '+310612345678',
    from: '+310687654321',
};

// Make the call
twilio.call(params).then(|resp| {
    // Handle the response, for example: resp.Sid
}).else(|err| {
    // Handle any errors that occurred
    err;
});
```

### SMS Message

Syntax: `message(params)`

#### Arguments

- `params`: _(thing)_ Parameters for the SMS message (requires a non-empty `body` or `sid`):
  - `body` _(str)_: The text content of the message.
  - `to` _(str)_: The destination phone number in E.164 format (e.g., `+310612345678`).
  - `from` _(str)_: Your Twilio phone number in E.164 format (e.g., `+310687654321`).

#### Example

```javascript
params = {
    body: 'Hello world!',
    to: '+310612345678',
    from: '+310687654321',
};

// Send the SMS message
twilio.message(params).then(|resp| {
    // Handle the response, for example: resp.Sid
}).else(|err| {
    // Handle any errors that occurred
    err;
});
```

### WhatsApp Message

Syntax: `message(params)`

#### Arguments

- `params`: _(thing)_ Parameters for the WhatsApp message:
  - `sid` _(str)_: The Content Template SID for the WhatsApp message.
  - `variables` _(str)_: A JSON-encoded string mapping template placeholders to values.
  - `to` _(str)_: The destination WhatsApp number prefixed with `whatsapp:` (e.g., `whatsapp:+310612345678`).
  - `from` _(str)_: Your Twilio WhatsApp sender number prefixed with `whatsapp:` (e.g., `whatsapp:+310687654321`).

#### Example

```javascript
params = {
    sid: "HXXXXXXXXXXX",
    variables: JSON.stringify({
        1: "coupon_code",
        2: "docs",
        3: "images/library-logo-resource2x.width-1000.png",
    }),
    to: 'whatsapp:+310612345678',
    from: 'whatsapp:+310687654321',
};

// Send the WhatsApp message
twilio.message(params).then(|resp| {
    // Handle the response, for example: resp.Sid
}).else(|err| {
    // Handle any errors that occurred
    err;
});
```
## Installation

To install the Twitch SDK into your existing NPM module, simply type `npm install twitch-sdk --save`. This will download the SDK for you to use in your application.

## Loading

To integrate the Twitch JavaScript SDK in your Node application, follow these steps:

First, register a [new client application][]. Record the **Client ID** and **Client Secret** you receive in a safe place.

To load and initialize the SDK, add the following code to your main file, filling in the __Client ID__ of your app:

```javascript
var Twitch = require("twitch-sdk");

Twitch.init({clientId: 'YOUR_CLIENT_ID_HERE'}, function(error, status) {
  // the sdk is now loaded
});
```

You can now perform actions that do not require authorization or have your users log in to Twitch for additional permissions.

[new client application]: http://www.twitch.tv/kraken/oauth2/clients/new

### Login

You need a GUI for login to work. As of version **0.3**, this SDK is compatible with [Electron](http://electron.atom.io) and [NW.js](http://nwjs.io).

First, you need to set your redirect URI. Go to the Twitch Connections settings of your app and set the *Redirect URI* to `https://api.twitch.tv/kraken/`. The SDK uses that as the 'dummy' page to retrieve its tokens.

To add login functionality, you need to have the SDK initialized with the GUI.

For **Electron**, you can initialize with the following code:

```javascript
// This code needs to be run in the main process
var Twitch = require("twitch-sdk");

Twitch.init({clientId: 'YOUR_CLIENT_ID_HERE', electron: true}, function(error, status) {
  // the SDK is now loaded with Electron
});
```

If you want to use **NW.js**, you can initialize the SDK with the following:

```javascript
// This code needs to be run in an existing window.
var gui = require('nw.gui');
var Twitch = require("twitch-sdk");

Twitch.init({clientId: 'YOUR_CLIENT_ID_HERE', nw: gui}, function(error, status) {
  // the SDK is now loaded with NW.js
});
```

#### Assets

You may use these assets for the Twitch Connect button:

![Connect Light](http://ttv-api.s3.amazonaws.com/assets/connect_light.png)

![Connect Dark](http://ttv-api.s3.amazonaws.com/assets/connect_dark.png)
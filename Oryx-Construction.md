### Creating An Instance

It's straightforward to create an Oryx instance, you simply pass an Express app to the constructor alongside an optional options object. Should you wish to use multiple Express applications with Oryx, you will have to create multiple Oryx instances. This is due to models being attached to the instance, and each instance having a Waterline state.

Creating a Oryx instance looks something like this:

```javascript
var express = require('express');
var Oryx = require('oryx');

var app = express();

var options = { };

var oryx = new Oryx(app, options);
```

*Note: if the options object is empty, feel free to omit it.*

### Available Options

Any of the following options can be provided in the construction of Oryx:

**app_root**

This option allows you to specify the root directory of your application - this is because all paths used by Oryx are **relative** to the application root. Oryx will try a best effort to figure out the root of your application, and it works well in most cases - but in case something appears to be resolving incorrectly, you can always set this manually.

**config_root**

Due to Oryx being able to load configurations, you can also specify the root of all your configuration files. Remember this is **relative** to the root of your application. This value defaults to 'config', which means it would load from a `config` directory in the root of your application.

**log_level**

Oryx uses the popular [Winston](https://github.com/winstonjs/winston) library for logging. This option will simply set the log level of the Winston instance being used. The default logging level is 'debug'.

**profile**

This profile string is used when loading the correct profile for Oryx. If this value is not set, it will attempt to use the value of the `NODE_ENV` profile variable as this is typically used alongside Express applications. If `NODE_ENV` is also undefined, a value of 'default' will be used - which is just the usual profile to allow Oryx to run without issue. You can read more about profile settings [here](https://github.com/zackehh/oryx/wiki/Defining-Profiles).

### Example

Here is an example of all settings described above being used:

```javascript
var oryx = new Oryx(app, {
    app_root: '/tmp/my-app',       // the app root is now /tmp/my-app
    config_root: 'configuration',  // remember, this is relative == /tmp/my-app/configuration
    log_level: 'info',             // make Winston less chatty
    profile: 'development'         // this will merge 'development.js' over the default configuration
});
```

### Instance Properties

Once an instance has been created, Oryx allows access to some useful values:

|Option  |Description                                                           |
|:------:|----------------------------------------------------------------------|
|app     |the underlying Express app being used by the instance                 |
|app_root|the application root as defined by the user or automatically generated|
|config  |the resulting configuration after being loaded based on profile values|
|logger  |the underlying Winston instance powering this Oryx instance           |
|orm     |the ORM (Waterline) instance being used by this instance              |
|profile |the profile string Oryx is configured under                           |

All of the above are placed into Oryx after they have been generated, so changing them will only cause issues later - it will not change the current state of Oryx.
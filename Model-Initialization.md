### The Basics

After models have been created following the [definition guide](https://github.com/zackehh/oryx/wiki/Model-Definition), it's pretty simple to load them into an Oryx instance. Simply calling the `models` method will do this wiring, using the default `models` directory.

```javascript
oryx.models(function (err, models){
    if(err){
        throw err;
    }
    console.log("Loaded models: " + JSON.stringify(models));
});
```

### Custom Locations

Of course, you can define custom locations to load your models from using the `path` option. This property can be either a String or an Array of Strings, to tell Oryx to load from your specified locations. Please note that these Strings must point to a directory to load models from - you cannot currently define a specific model file.

Below is an example of telling Oryx to a custom model location:

```javascript
oryx.models({
    path: 'custom_models' // remember this is *relative* to the application root
}, function (err, models){
    if(err){
        throw err;
    }
    console.log("Loaded models: " + JSON.stringify(models));
});
```

And then to define many model locations:

```javascript
oryx.models({
    path: ['mongo_models','mysql_models']
}, function (err, models){
    if(err){
        throw err;
    }
    console.log("Loaded models: " + JSON.stringify(models));
});
```

Rather than fail silently, if an invalid directory is specified (either due to permissions or just non-existence) an error will be passed to the callback or Promise.

### Things To Remember

All model wiring **must** happen in a single call to `models()`. This is due to the fact models are registered with Waterline, and Waterline cannot be initialized twice (per instance).

If you're planning on using model-generated routes exposed by Oryx, then you need to ensure that you are calling the `routes` method **after** your call to `models`. This is because `routes` is the place which defines your API, and your models are attached to each of your API versions. Once models have been loaded, they're surfaced on the Oryx instance via `oryx.models`. This is also the only way to interact with your models if you haven't exposed them on a loaded API.

If you don't have any routes, but you wish to expose your models, you can simply create an API stub and [tell Oryx to load it](https://github.com/zackehh/oryx/wiki/Initializing-Routes). This file does not have to contain anything more than the following:

```javascript
var express = require('express');
var router = express.Router();

module.exports = router;
```
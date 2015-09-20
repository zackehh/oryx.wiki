### A Typical Structure

To begin with, we'll take a look at how easy it is to get started with Oryx. I typically lay out my projects in an Express v4 fashion. This looks as follows (all irrelevant directories are omitted):

```
my-app/
  config/
  models/
  routes/
    api/
```

As such, the default values will assume that this is the structure you're working with when using Oryx. Naturally you can override this, but the quick guide below will make this assumption.

### Setting Up

Let's look at how you load any models and routes at the start of your application lifecycle. Please note that you need to load all models on an Oryx instance before you call routes. This is due to models which have been attached to the instance being used in route generation.

```javascript
var bodyParser = require('body-parser');
var express = require('express');
var Oryx = require('oryx');

var app = express();

app.use(bodyParser.json({ type: '*/*' }));

var oryx = new Oryx(app);

// start loading your models - you get back an error (if there is one)
// and a list of the models which have been loaded
oryx.models(function (err, models){
    if(err){
        throw err;
    }
    console.log('Generated models: ' + JSON.stringify(models));
    
    // start loading your routes, you also get back an error if there is one
    // and a list of all versions loaded (all directories, basically)
    oryx.routes(function (err, versions){
        if(err){
            throw err;
        }
        console.log('Generated APIs: ' + JSON.stringify(versions));
        
        // begin listening once
        // everything is loaded
        app.listen(3000);
    });
});
```

And that's it! All your models have been loaded and your routes attached to your application.

### Shorthand

For the lazy amongst us there's a shorthand to the above (a.k.a. using Oryx with default values):

```javascript
var bodyParser = require('body-parser');
var express = require('express');
var Oryx = require('oryx');

var app = express();

app.use(bodyParser.json({ type: '*/*' }));

var oryx = new Oryx(app);

// autowire will load your models and then your routes, providing
// any potential error and a list of models and versions to a callback
oryx.autowire(function (err, models, apis){
    if(err){
        throw err;
    }
    console.log('Generated models: ' + JSON.stringify(models));
    console.log('Generated APIs: ' + JSON.stringify(apis));
            
    // listen on port 3000
    app.listen(3000);
});
```

You can learn more about the autowiring shorthand [here](https://github.com/zackehh/oryx/wiki/Autowiring)
### Promises

The above examples are showing a callback-driven version of the Oryx API. It's also possible to use a Promise interface, courtesy of [Bluebird](https://github.com/petkaantonov/bluebird). This is as follows:

```javascript
var bodyParser = require('body-parser');
var express = require('express');
var Oryx = require('oryx');

var app = express();

app.use(bodyParser.json({ type: '*/*' }));

var oryx = new Oryx(app);

oryx.autowire()
    .then(function (models, apis){
        console.log('Generated models: ' + JSON.stringify(models));
        console.log('Generated APIs: ' + JSON.stringify(apis));
            
        app.listen(3000);
    })
    .catch(function (err){
        throw err;
    });
```
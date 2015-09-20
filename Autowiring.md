Due to the dependency of calling `models()` before calling `routes()`, there is a nice little shorthand for doing so in a single call: `autowire()`.

This method takes an optional options object in order to control what is passed to both `models()` and `routes()`. 

```javascript
oryx.autowire({ models: { }, routes: { } }, function (err, models, apis){
    if(err){
        throw err;
    }
    console.log('Generated models: ' + JSON.stringify(models));
    console.log('Generated APIs: ' + JSON.stringify(apis));
});
``` 

Everything under the `models` key is passed to the `models()` call, and likewise for the `routes` key. This allows you to set up everything at once.

If you want to simply use the default values, you can omit this options object.

```javascript
oryx.autowire(function (err, models, apis){
    if(err){
        throw err;
    }
    console.log('Generated models: ' + JSON.stringify(models));
    console.log('Generated APIs: ' + JSON.stringify(apis));
});
``` 
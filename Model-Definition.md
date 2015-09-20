Disclaimer: At the present time, Oryx uses [Waterline](https://github.com/balderdashy/waterline) to define models. As such, it would be helpful to become familiar with the Waterline library in advance of using the model loading of Oryx.

### The Basics

It's extremely simple to define a model, you just create a JavaScript file in your models directory, defining a function which returns a Waterline model. The interface Oryx requires looks like the below:

```javascript
module.exports = function (Waterline){

    return my_model;

};

```

The reason for the function interface is so that a single instance of Waterline can be passed in as needed, without forcing the user to define and require it manually (who wants to bother with that?).

You then just return an instance of a Waterline extension, for example a User model:

```javascript
module.exports = function (Waterline){

    return Waterline.Collection.extend({
        identity: 'user',

        connection: 'default',

        attributes: {
            firstName: 'string',
            lastName: 'string'
        }
    });

};

```

### Route Inclusion

In addition to the Waterline schemas and arguments, you get some Oryx-y goodness. Namely, models will have a default set of APIs attached to them - this is documented [here](https://github.com/zackehh/oryx/wiki/Model-Routing). 

However it's very possible that these routes are undesirable for some models - for example, you might want to skip the `DELETE` endpoint for a `User` model. For this reason, you can define two extra properties on your returned model; `includes` and `excludes`. These properties define which routes you may wish to include (i.e. only include those defined) or exclude (only include those not defined). If you use both, the cross-section is handled accordingly; for example defining `GET /` in both would lead it to being excluded (exclusion always overrides inclusion - it seems to make sense logically). 

**Excluded items always override included items.**

Oryx allows for both `glob` matching, and `regex` matching. If the field is a String, it will be treated as a glob, and if it's RegExp, it will naturally be treated as regex.

```javascript
module.exports = function (Waterline){

    return Waterline.Collection.extend({
        identity: 'user',

        connection: 'default',

        attributes: {
            firstName: 'string',
            lastName: 'string'
        },

        includes: ['GET /'],  // glob
        includes: [/GET \//]  // regex
    });

};

```

### Custom Routes

The next logical step to models is to allow a developer to define custom routes on a model, so they're strapped to the API when the routes are bootstrapped. For this reason, you may define a `custom_routes` field inside your model. This field should be an Object, with keys matching [the accepted patterns for routes](https://github.com/zackehh/oryx/wiki/Model-Routing#route-syntax).

These routes will accept 3 parameters; `model`, `req`, and `res`. From there you may carry out any custom logic using your model. Please be aware that Oryx isn't going to do anything with the `res` object, so it becomes your responsibility to send a response to the client. 

It should also be noted that custom routes will **override** any default routes. Here's an example of defining a custom route. This route will override the default behaviour of `GET /`.

```javascript
module.exports = function (Waterline){

    return Waterline.Collection.extend({
        identity: 'user',

        connection: 'default',

        attributes: {
            firstName: 'string',
            lastName: 'string'
        },

        custom_routes: {

            'GET /': function (model, req, res){
                res
                  .status(200)
                  .json({ name: model.name })
                  .end();
            }

        }
    });

};

```
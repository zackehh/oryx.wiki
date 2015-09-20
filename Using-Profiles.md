### Setting Up

Once you have [defined your profiles](https://github.com/zackehh/oryx/wiki/Defining-Profiles), it's pretty straightforward to start using them. Let's consider such a directory structure, with `config` being our designated configuration directory.

```
config/
  environments/
    production.js
    development.js
  default.js
```

### Using Default Values

So the first case to understand is how to avoid using **any** specific configurations (i.e. just the defaults). There are a couple of subtleties to this so it's good to make it clear at this point.

You could assume that doing the following will just not load any addition configuration options:

```javascript
// note how we haven't passed the 'profile'
// option to the Oryx constructor
var oryx = new Oryx(app, {
    app_root: '/tmp/my-app',
    config_root: 'config',
    log_level: 'info'
});
```

This would be true, were it not the case that Oryx will fall back to the `NODE_ENV` environment variable if no option is specified. This is due to this option being used heavily alongside Express. So if you want to load the defaults, you need to ensure that this value is not defined in your environment.

You can also overload the constructor property for profile to load the default configuration again; this will guarantee that only the defaults will be loaded (and Oryx will avoid the pointless merge):

```javascript
// using 'default' will merge the default
// values over itself, resulting in a clean
// set of default values
var oryx = new Oryx(app, {
    app_root: '/tmp/my-app',
    config_root: 'config',
    log_level: 'info',
    profile: 'default'
});
```

### Using During Construction

By now it should be obvious that you would typically define your profile when you construct Oryx. For example, if I wanted to load the `development` profile over the top of the defaults I would simply tell Oryx:

```javascript
// load the 'development' profile
var oryx = new Oryx(app, {
    profile: 'environments/development' // we can use relative paths 
});
```

That's all there is to it, folks. You're now using the development profile.

### Using Via Environment Variables

As mentioned above, you can also rely on the `NODE_ENV` property to specify your profile. To do this you can simply set it when starting your Oryx powered application:

```bash
$ NODE_ENV=environments/production node ./bin/www
```

And your application will execute using the production profile.

### Usage Gotchas

The biggest gotcha out of the above is that the constructor will **override** the `NODE_ENV` variable, so make sure you're using one or the other; try to avoid setups which rely on both (at least in the context of Oryx). 

### Accessing Configurations

The initial goal of configurations was simply to aid with loading things internally to Oryx,  however there's no reason you can't simply take advantage of this feature in other aspects of your application. For this reason it was expanded (slightly) and surfaced on the Oryx instances, to provide easy access:

```
var oryx = new Oryx(app, {
    profile: 'development'
});

oryx.config; // the resulting (immutable) config settings
```
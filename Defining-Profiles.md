Oryx provides convenient configurations, allowing for profile based overrides. The default location for any configuration files is the `config` directory in the root of your application, but can be customised when [creating a Oryx instance](https://github.com/zackehh/oryx/wiki/Oryx-Construction). You should always have a default configuration inside your configuration directory. Your setup will look something like this when using the defaults:

```
my-app/
  config/
    default.js
```

*Note: aside from default.js, the names of all other profile are totally customisable.*

### How It Works

The idea behind configuration loading is to remove the pain of environment-specific options (although really you could just load based on whatever you wanted). Oryx does this by merging the chosen profile's configuration file over the default configuration file. If no default configuration is provided, Oryx will generate one (a default default, if you will).

Profiles do not necessarily need to be inside the same directory as `default.js` - the path will be loaded relatively. For example if the profile is set to `environments/development.js`, it would be loaded from `config/environments/development.js` (assuming default locations are being used). Likewise, you could traverse upwards with something like `../` - although since [you can define your config directory](https://github.com/zackehh/oryx/wiki/Oryx-Construction), there's really no reason to do this.

To provide an example of how this works, consider the example below.

```
// config/default.js
module.exports = {
  
  "database":{
    "hostname": "localhost",
    "port": 8080
  },
  
  "name": "my-app"
  
};

// config/production.js
module.exports = {
  
  "database":{
    "hostname": "example.com",
    "port": 80
  }
  
};

// final config
module.exports = {
  
  "database":{
    "hostname": "example.com",
    "port": 80
  },
  
  "name": "my-app"
  
};
```

*Note: all merging is done using [lodash.merge](https://lodash.com/docs#merge).*

### Waterline Configuration

The only special case for a configuration is the `waterline` field in the top level of your configuration. If this value is not set a default value will be placed in this field, using the Waterline in-memory adapter for persistence.

You can view instructions on how to get started with Waterline in their [documentation](https://github.com/balderdashy/waterline-docs/blob/master/introduction/getting-started.md).
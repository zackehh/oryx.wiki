### Default Handling

Oryx's route handling is built with API versioning in mind. As such the defaults assume the following directory structure:

```
my-app/
  routes/
    api/
      v1/
      v2/
```

If you call `routes()`, Oryx will scan the `my-app/routes/api` directory and automatically require in any directories fitting the `v\d+` pattern which contain an `index.js`. It will then use this version in your API path, so the above would create both of these versions:

```
/api/v1/...
/api/v2/...
```

### API Prefix

If you want to override the default API prefix of `/api`, you can define `root` in your call to `routes()`. Oryx will use the provided String instead to mount your API. 

```javascript
oryx.routes({
    root: '/test'
}, function (err, apis){
    if(err){
        throw err;
    }
    console.log("Loaded APIs: " + JSON.stringify(apis));
});
```

which would result in:

```
/test/v1/...
/test/v2/...
```

# Overriding API Paths

If you prefer to keep your API in a different directory, you can use the `path` option when calling `routes()` to define the location to look in. For example, if you have your API in the top level:

```
my-app/
  api/
    v1/
    v2/
```

You would initialize like this:

```javascript
oryx.routes({
    path: './api' // remember this is relative to your Oryx app root
}, function (err, apis){
    if(err){
        throw err;
    }
    console.log("Loaded APIs: " + JSON.stringify(apis));
});
```

### Custom API Loading

If you don't want to load all APIs in a directory, or you want more fine-grained control over exactly what is loaded, you can pass an `apis` field (which overrides all else) to the `routes()` call. This field should be either a single Object or an Array of Objects, each with a `path` key to define where the API is location (relative to the application root).

Each object can also include an optional `base` or `version` key. These keys define the namespace the API will be loaded to. For example, a base of `test` will load an API under `/api/test`. Both `base` and `version` do the same thing, except that `version` has a check to ensure the pattern is a versioned pattern (`v\d+`). If both are defined, `version` is used. If neither are defined, Oryx will strip the last section of the path, e.g. `my-app/routes/api/test => /api/test`.

```javascript
oryx.routes({
    apis: [
        {
            // /api/v1
            version: 'v1',
            path: './api/v1' // relative to Oryx app root!
        },
        {
            // /api/test
            base: 'test',
            path: './api/v2'
        },
        {
            // ignored, doesn't match pattern
            version: 'test',
            path: './api/v2'
        },
        {
            // /api/v2
            path: './api/v2'
        },
    ]
}, function (err, apis){
    if(err){
        throw err;
    }
    console.log("Loaded APIs: " + JSON.stringify(apis));
})
```


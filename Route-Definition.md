### Versioned APIs

Oryx doesn't offer anything too exciting with defining routes except the potential to easily version an API. The real gains come when you use routes in conjunction with models, allow Oryx to surface models on your API quickly and easily. It does, however, remove the hassle of loading routes by hand; so if you're not planning on using models, Oryx still provides some niceties in this aspect.

Below is an example of a directory structure which will automatically version your API against versions `/api/v1` and `/api/v2`. By default, your API will be hosted on an `/api` endpoint - however this can be overridden during TODO initialization.

```javascript
my-app/
  routes/
    api/
      v1/
        index.js
      /v2
        index.js
```

In the example above, Oryx will traverse your `api` directory and pluck out all versioned directories (i.e. those matching `v\d+`). It will then `require` the `index.js` file in each of these directories as an entry point into that API version. Assuming you're using the `router` of Express, you can then control endpoints as you see fit from that point onwards - it will all be hosted on `/api/<version>`.

### Router Example

In case you're unfamiliar with the Express `router` usage, below is an example.

```javascript
var express = require('express');
var router = express.Router();

router.get('/', function (req, res){
  res
    .status(200)
    .json({
      message: 'Hello, World!'
    })
    .end();
});

router.get('/:message', function (req, res){
  res
    .status(200)
    .json({
      message: req.query.message
    })
    .end();
});

module.exports = router;
```

Assuming this is in the `my-app/routes/api/v1/index.js` file, the outcome would be the following routes:

```
GET /api/v1/
GET /api/v1/:message
```

You cane use call `router.use` inside your `index.js` to begin to form your API.

```javascript
var express = require('express');
var router = express.Router();

// require in more routes
router.get('/app', require('./lib/app'));
router.use('/user', require('./lib/user'));

module.exports = router;
```
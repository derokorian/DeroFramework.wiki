# How to use configuration #
* Configuration used by the Framework is defined in dero/config/*.json
* Configuration used by the application (or for application overrides to the framework config) should be defined in app/config/*.json
* Configuration defined specific for this environment, all settings in here should exist in application or framework already and simply need overridden, should exist in config/*.json

## Examples ##
### Framework configuration ###
The framework starts the session handler, and therefore needs session configuration, so we start with dero/config/security.json
```
#!json
{
  "sessions": {
    "name": "DFW_SESSION",
    "lifetime": 604800
  }
}
```

But we want our application to be BLOG_SESSION for the session name, so we have app/config/security.json
```
#!json
{
  "sessions": {
    "name": "BLOG_SESSION"
  }
}
```

And for this environment we want the lifetime to be much longer, so we have config/security.json
```
#!json
{
  "sessions": {
    "lifetime": 123604800
  }
}
```

### Application configuration ###
Since only our app needs flickr settings, so we have app/config/flickr.json
```
#!json
{
  "api_key": null,
  "secret": null,
  "favorite_bar": {
    "photoset": "72157629096003262",
    "userid": "57781201@N05"
  }
}
```

But we need to set the api_key and secret, since we don't want it in the repo, we'll treat it as if its environmentally specific, and create config/flickr.json
```
#!json
{
  "api_key": "some string with the actual key",
  "secret": "another string, with the secret this time"
}
```

### Accessing values ###
Accessing values is as simple as calling Dero\Core\Config::GetValue() with the correct arguments.
```
#!php
<?php
// Accessing session name
$sName = Config::GetValue(
    'security', // The first argument is the name of the config file
    'sessions', // The following arguments are the nested keys defined in that file
    'name'
);

// Accessing flickr secret
$sSecret = Config::GetValue('flickr', 'secret');
```

> [[Home]] ▸ [[API Reference]] ▸ **Google Plus**

## Setup

Google Plus SDK can be setup using following method and settings:
``` javascript
/**
 * Setup Google Plus SDK
 *
 * @return Object
 */
new Socialmedia.GooglePlus( settings );
```
The `settings` object is **optional** and can be collection of following parameters:
``` javascript
/**
 * Google APP ID / Client ID
 *
 * @type: String
 * @default: NULL
 * @throws: Error if appid or client_id not a string
 */
appid: 'abc0123456789xyz' 
OR
client_id: 'abc0123456789xyz'

/**
 * Cookie Policy
 *
 * @type: String
 * @default: 'single_host_origin'
 */
cookiepolicy: 'single_host_origin'

/**
 * Scope
 *
 * @type: String
 * @default: 'https://www.googleapis.com/auth/plus.login'
 * @link: https://developers.google.com/oauthplayground/
 */
scope: 'https://www.googleapis.com/auth/plus.login'

/**
 * Callback with OAuth Response on load
 *
 * @type: Function
 * @default: Anonymous Function
 */
callback: function(authResponse) {}
```

## API
`socialmedia` exposes following API for Google Plus platform:

<a href="#share" name="share">#</a> gplus.**Share**({...})
``` javascript
/**
 * Share a link to Google+
 *
 * @param: Object options
 * @return: Void
 */

gplus.Share(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Absolute URL to share
 *
 * @type: String
 * @default: Current URL
 */
link: ''

/**
 * Language for the share dialog UI
 *
 * @type: ISO String
 * @default: 'en'
 */
lang: 'en'
```

<a href="#signin" name="signin">#</a> gplus.**SignIn**({...})
``` javascript
/**
 * Enable Google OAuth for users
 *
 * @param: Function callback
 * @return: OAuth Response Object
 * @throws: Error if client_id/app_id are missing
 */

gplus.SignIn(Function callback);
```

## References:
1. [Google+ JavaScript SDK](https://developers.google.com/+/web/share/)

> Next: [[Pinterest]]

[![Analytics](https://ga-beacon.appspot.com/UA-50688851-1/socialmedia/wiki/Google-Plus)](https://github.com/igrigorik/ga-beacon)
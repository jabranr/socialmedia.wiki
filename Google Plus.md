> [[Home]] ▸ [[API Reference]] ▸ **Google Plus**

## Setup

Google Plus SDK can be setup using following method and settings:
``` javascript
/**
 * Setup Google Plus SDK
 *
 * @return Object
 */
new Socialmedia.GooglePlus();
```

## API
`socialmedia` exposes following API for Google Plus platform:

<a href="#share" name="share">#</a> gplus.**Share**({...})
``` javascript
/**
 * Share a link to Google+
 *
 * @param Object options
 * @return Void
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
 * @default: en
 */
lang: 'en'
```

## References:
1. [Google+ JavaScript SDK](https://developers.google.com/+/web/share/)

> Next: [[Pinterest]]

[![Analytics](https://ga-beacon.appspot.com/UA-50688851-1/socialmedia/wiki/Google-Plus)](https://github.com/igrigorik/ga-beacon)
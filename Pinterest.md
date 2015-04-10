> [[Home]] ▸ [[API Reference]] ▸ **Pinterest**

## Setup

Pinterest SDK can be setup using following method and settings:
``` javascript
/**
 * Setup Pinterest SDK
 *
 * @return Object
 */
new Socialmedia.Pinterest();
```

## API
`socialmedia` exposes following API for Pinterest platform:

<a href="#pinit" name="pinit">#</a> pintrest.**Pinit**({...})
``` javascript
/**
 * Pin a link to Pinterest boards
 *
 * @param Object options
 * @return Void
 */

pinterest.Pinit(Object options);
```

The `options` object accepts following parameters:
``` javascript

/**
 * Absolute URL to Pin
 *
 * @type: String
 * @default: Current URL
 */
link: ''

/**
 * Absolute URL to an image for the Pin
 *
 * @type: String
 * @default: Open Graph image URL
 */
image: ''

/**
 * Description to add to the Pin
 *
 * @type: String
 * @default: NULL
 */
description: ''
```

## References:
1. [Pinterest JavaScript SDK](https://developers.pinterest.com/pin_it/)

> Next: [[Contribute]] :+1:

[![Analytics](https://ga-beacon.appspot.com/UA-50688851-1/socialmedia/wiki/Pinterest)](https://github.com/igrigorik/ga-beacon)
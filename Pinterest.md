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

<a href="#pinit" name="pinit">#</a> pintrest.**Pinit(Object options)**
``` javascript
/**
 * Pin a link to Pinterest boards
 *
 * @param Object options
 * @return Void
 */

pinterest.Pinit({...});
```

The `options` object is made of following parameters:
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
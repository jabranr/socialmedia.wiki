> [[Home]] ▸ [[API Reference]] ▸ **Facebook**

## Setup

Facebook SDK can be setup using following method and settings:
``` javascript
/**
 * Setup Facebook SDK
 *
 * @param Object settings
 * @return Object
 */
new Socialmedia.Facebook( settings );
```
The `settings` object is made of following parameters:

**Required parameter**
```javascript
/**
 * Facebook APP ID
 *
 * @type: String|Numeric String
 * @default: NULL
 * @throws: TypeError
 */
appid: '0123456789'
```

**Setup Parse**

You must provide Parse app ID and Key to enable support for Parse. Create a Parse app at [https://www.parse.com/apps](https://www.parse.com/apps) and get app ID and Key to use.

```javascript
/**
 * Parse App ID
 *
 * @type: String
 * @default: NULL
 * @throws: Error if Parse App Key is missing
 */
parseId: 'abc123456789xyz'

/**
 * Parse App Key
 *
 * @type: String
 * @default: NULL
 * @throws: Error if Parse App ID is missing
 */
parseKey: 'abc123456789xyz'
```

**Optional parameters**
```javascript
/**
 * Load SDK with different locale
 *
 * @type: String
 * @throws: TypeError if not a string
 * @default: 'en_US'
 */
locale: 'ur_PK'

/**
 * Enable/disable SDK to check
 * user login status itself
 *
 * @type: Boolean
 * @default: false
 */
status: false

/**
 * Enable/disable XFBML
 * XFBML parses & renders Facebook elements in app
 * This option will always be FALSE when using Parse.
 *  
 * @type: Boolean
 * @default: true
 */
xfbml: true

/**
 * Enable/disable cookies for session storage
 *
 * @type: Boolean
 * @default: true
 */
cookie: true

/**
 * Enable/disable Frictionless requests
 *
 * @type: Boolean
 * @default: false
 */
requests: false

/**
 * Load specific Facebook SDK version
 *
 * @type: String
 * @default: Latest
 */
version: 'v2.4'

/**
 * Enable/disable debug mode with uncompressed version
 *
 * @type: Boolean
 * @default: false
 */
debug: false

/**
 * Facebook Canvas autogrow on content update
 * This option will always be FALSE when using Parse.
 *
 * @type: Boolean
 * @default: true
 */
autogrow: true

/**
 * Channel URL for Cross-Origin Resource Sharing (CORS)
 *
 * @type: String
 * @default: NULL
 */
channel: ''

/**
 * Asynchronous callback function
 *
 * Any methods that rely on Facebook SDK must
 * be called using this callback function as it
 * runs asynchronously after Facebook SDKs are loaded.
 *
 * This function runs FB.getLoginStatus in background
 * and returns a Graph API Object with current user status
 *
 * @type: Function
 * @param: Graph API Object response
 * @default: Function
 */
callback: function(response) {}
```

## API
`socialmedia` exposes following API for Facebook platform:

<a href="#addfriend" name="addfriend">#</a> facebook.**AddFriend**({...})
``` javascript
/**
 * Send a Facebook user friend request
 *
 * @param Object options
 * @return Void
 */

facebook.AddFriend(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * ID or username of Facebook user
 *
 * @type: String
 * @default: NULL
 */
id: ''

/**
 * Hashtag to include in tweet
 *
 * @type: Function
 * @param: Object Graph API response
 * @default: Function
 * @return: Mix|Object|Boolean
 */
callback: function(response) {}
```

<a href="#addtopage" name="addtopage">#</a> facebook.**AddToPage**()
``` javascript
/**
 * Add current app to a
 * Facebook page as Tab app.
 *
 * @return Void
 */

facebook.AddToPage();
```

<a href="#invite" name="invite">#</a> facebook.**Invite**({...})
``` javascript
/**
 * Invite friends to the app by using
 * apprequest dialog
 *
 * @param Object options
 * @return Void
 */

facebook.Invite(Object options);
```
The `options` object accepts following parameters:
``` javascript
/**
 * Title of invite dialog
 *
 * @type: String
 * @default: NULL
 */
title: ''

/**
 * Message for invite dialog
 *
 * @type: String
 * @default: NULL
 */
message: ''

/**
 * Facebook user IDs to send a request
 *
 * @type: Array
 * @default: NULL
 */
to: []

/**
 * Facebook user IDs to exclude
 * from friend list in invite dialog
 *
 * @type: Array
 * @default: NULL
 */
exclude_ids: []

/**
 * Number of maximum recipients to select
 * from friend list in invite dialog
 *
 * @type: Integer
 * @default: NULL
 */
max_recipients: 0

/**
 * Custom data to send within invite request
 *
 * @type: Object
 * @default: NULL
 */
data: {}

/**
 * Callback function with Graph API
 * response object
 *
 * @type: Function
 * @default: NULL
 * @return: Graph API response Object
 */
callback: function(response) {}
```

<a href="#pay" name="pay">#</a> facebook.**Pay**({...})
``` javascript
/**
 * Pay with Facebook payment system
 *
 * @param Object options
 * @return Void
 */

facebook.Pay(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Absolute URL of a product
 *
 * @type: String
 * @default: NULL
 */
product: ''

/**
 * Callback function with Graph API
 * response object
 *
 * @type: Function
 * @default: NULL
 * @return: Graph API response Object
 */
callback: function(response) {}
```


<a href="#send" name="send">#</a> facebook.**Send**({...})
``` javascript
/**
 * Send a link to Facebook friends
 *
 * @param Object options
 * @return Void
 */

facebook.Send(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Absolute URL to share
 *
 * @type: String
 * @default: NULL
 */
link: ''
```

<a href="#share" name="share">#</a> facebook.**Share**({...})
``` javascript
/**
 * Share a link to Facebook timeline
 *
 * @since Facebook SDK v2.0
 * @param Object options
 * @return Void
 */

facebook.Share(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Absolute URL to share
 *
 * @type: String
 * @default: NULL
 */
href: ''

/**
 * Callback function with
 * Graph API response object
 *
 * @type: Function
 * @default: NULL
 * @return: Graph API response Object
 */
callback: function(response) {}
```

<a href="#share-og" name="share-og">#</a> facebook.**ShareOpenGraph**({...})
``` javascript
/**
 * Share a Graph API Object to Facebook timeline
 *
 * @since Facebook SDK v2.0
 * @param Object options
 * @return Void
 */

facebook.ShareOpenGraph(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Open Graph API action type
 *
 * @type: String
 * @default: NULL
 * @example: 'og.likes'
 */
action_type: ''

/**
 * Open Graph API action properties
 * in JSON key/value format
 *
 * @type: Object
 * @default: NULL
 * @example: {object: 'https://twitter.com/socialmedia_js'}
 */
action_properties: {}

/**
 * Callback function with
 * Graph API response object
 *
 * @type: Function
 * @default: NULL
 * @return: Graph API response Object
 */
callback: function(response) {}
```
<a href="#feed" name="feed">#</a> facebook.**Feed**({...})
``` javascript
/**
 * Share a link to Facebook timeline
 *
 * @deprecated Facebook SDK v2.0
 * @param Object options
 * @return Void
 */

facebook.Feed(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Title of the share dialog
 *
 * @type: String
 * @default: NULL
 */
name: ''

/**
 * Absolute URL to share
 *
 * @type: String
 * @default: NULL
 */
link: ''

/**
 * Absolute URL to an image
 * to be dislayed in share dialog
 *
 * @type: String
 * @default: NULL
 */
picture: ''

/**
 * Caption to be dislayed in share dialog
 *
 * @type: String
 * @default: NULL
 */
caption: ''

/**
 * Description to be dislayed in share dialog
 *
 * @type: String
 * @default: NULL
 */
description: ''

/**
 * Callback function with
 * Graph API response object
 *
 * @type: Function
 * @default: NULL
 * @return: Graph API response Object
 */
callback: function(response) {}
```
<a href="#scroll-canvas" name="scroll-canvas">#</a> facebook.**scroll**({...})
``` javascript
/**
 * Scroll a Facebook Canvas
 *
 * @param Object options
 * @return Void
 */

facebook.scroll(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Horizontal position to scroll to
 *
 * @type: Integer
 * @default: NULL
 */
x: 0

/**
 * Vertical position to scroll to
 *
 * @type: Integer
 * @default: NULL
 */
y: 0
```

<a href="#set-canvas-size" name="set-canvas-size">#</a> facebook.**setSize**({...})
``` javascript
/**
 * Set a default size for Facebook Canvas
 *
 * @param Object options
 * @return Void
 */

facebook.setSize(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Width of the Facebook Canvas
 *
 * @type: Integer
 * @default: NULL
 */
width: 0

/**
 * Height of the Facebook Canvas
 *
 * @type: Integer
 * @default: NULL
 */
height: 0
```

## References:
1. [Read more about frictionlessRequests](https://developers.facebook.com/docs/games/requests/v2.0#frictionless-requests)
2. [Facebook JavaScript SDK](https://developers.facebook.com/docs/javascript/)
3. [Facebook SDK FB.ui](https://developers.facebook.com/docs/javascript/reference/FB.ui/)

> Next: [[Twitter]]

[![Analytics](https://ga-beacon.appspot.com/UA-50688851-1/socialmedia/wiki/Facebook)](https://github.com/igrigorik/ga-beacon)
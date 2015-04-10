> [[Home]] ▸ [[API Reference]] ▸ **Twitter**

## Setup

Twitter SDK can be setup using following method and settings:
``` javascript
/**
 * Setup Twitter SDK
 *
 * @return Object
 */
new Socialmedia.Twitter();
```

## API
`socialmedia` exposes following API for Twitter platform:

<a href="#tweet" name="tweet">#</a> twitter.**Tweet**({...})
``` javascript
/**
 * Post a tweet
 *
 * @param Object options
 * @return Void
 */

twitter.Tweet(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Text to tweet
 *
 * @type: String
 * @default: NULL
 */
tweet: ''

/**
 * Hashtag to include in tweet
 *
 * @type: String
 * @default: NULL
 */
hashtag: ''

/**
 * Recommend other Twitter users in tweet
 *
 * @type: String
 * @default: NULL
 */
recommend: ''

/**
 * Reference to another Twitter user in tweet
 *
 * @type: String
 * @default: NULL
 */
via: ''

/**
 * Absolute URL to tweet
 *
 * @type: String
 * @default: Current URL
 */
link: ''
```

<a href="#follow" name="follow">#</a> twitter.**Follow**(...)
``` javascript
/**
 * Follow another Twitter user
 *
 * @param String screen_name to follow
 * @return Void
 */

twitter.Follow(String screen_name);
```

<a href="#hashtag" name="hashtag">#</a> twitter.**Hashtag**({...})
``` javascript
/**
 * Post a tweet (Similar to twitter.Tweet())
 *
 * @param Object options
 * @return Void
 */

twitter.Hashtag(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * Text to tweet
 *
 * @type: String
 * @default: NULL
 */
tweet: ''

/**
 * Hashtag to include in tweet
 *
 * @type: String
 * @default: NULL
 */
hashtag: ''

/**
 * Recommend other Twitter users in tweet
 *
 * @type: String
 * @default: NULL
 */
recommend: ''

/**
 * Absolute URL to tweet
 *
 * @type: String
 * @default: Current URL
 */
link: ''
```

<a href="#mention" name="mention">#</a> twitter.**Mention**({...})
``` javascript
/**
 * Post a direct tweet to another Twitter user.
 * Also known as Mention another user in tweet.
 *
 * @param Object options
 * @return Void
 */

twitter.Mention(Object options);
```

The `options` object accepts following parameters:
``` javascript
/**
 * screen_name of another Twitter user
 *
 * @type: String
 * @default: NULL
 */
username: ''

/**
 * Recommend other Twitter users in tweet
 *
 * @type: String
 * @default: NULL
 */
recommend: ''

/**
 * Text to tweet
 *
 * @type: String
 * @default: NULL
 */
tweet: ''
```

## References:
1. [Twitter JavaScript SDK](https://about.twitter.com/resources/buttons)

> Next: [[Google Plus]]

[![Analytics](https://ga-beacon.appspot.com/UA-50688851-1/socialmedia/wiki/Twitter)](https://github.com/igrigorik/ga-beacon)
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

**Tweet**
``` javascript
twitter.Tweet({
	String tweet,
	String hashtag,
	String recommend,
	String via,
	String link
});
```

**Follow another Twitter user**
``` javascript
twitter.Follow( String username );
```

**Post a Tweet with custom Hashtag, recommendations and link**
``` javascript
twitter.Hashtag({
	String hashtag,
	String recommend,
	String tweet,
	String link
});
```

**Tweet to another Twitter user directly by using Twitter Mention**
``` javascript
twitter.Mention({
	String username,
	String recommend,
	String tweet
});
```

### References:
1. [Twitter JavaScript SDK](https://about.twitter.com/resources/buttons)

> Next: [[Google Plus]]
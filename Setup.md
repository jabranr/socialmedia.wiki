Making the `socialmedia` setup most convenient is one of the core part of it's development. It is quick straight forward to setup the `socialmedia` and running in a project.

**Add `socialmedia` to a web project**

```html
<script src="path/to/socialmedia.js" type="text/javascript"></script>
```

**Initialize the required service(s)**

``` html
<script>

	var facebook, twitter, gplus, pinterest;

	// Facebook *
	facebook = new Socialmedia.Facebook({
		appid: '0123456789'
	});

	// Twitter
	twitter = new Socialmedia.Twitter();

	// Google Plus
	gplus = new Socialmedia.GooglePlus();

	// Pinterest
	pinterest = new Socialmedia.Pinterest();

</script>
```

\* Facebook setup requires [Facebook APP](https://developers.facebook.com) ID.

> Next: [[API Reference]]


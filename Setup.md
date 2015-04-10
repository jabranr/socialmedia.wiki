> [[Home]] ▸ **Setup**

Making the `socialmedia` setup most convenient is one of the core part of it's development. It is quick and straight forward to setup and running `socialmedia` in a project.
### Add `socialmedia` to a web project
```html
<script
	src="//cdn.jsdelivr.net/socialmedia/latest/socialmedia.min.js"
	type="text/javascript">
</script>
```
### Initialize required service(s)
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
<small>
* \* Facebook setup requires [Facebook APP](https://developers.facebook.com) ID.
* [Further reading & Example](http://jabran.me/projects/socialmedia-js/)
</small>

> Next: [[API Reference]]

[![Analytics](https://ga-beacon.appspot.com/UA-50688851-1/socialmedia/wiki/Setup)](https://github.com/igrigorik/ga-beacon)
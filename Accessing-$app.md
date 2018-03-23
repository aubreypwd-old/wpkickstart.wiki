`$app` is a static variable placed inside of the `app()` function. In some instances accessing `app()` to early does not allow things to get setup properly. To fix this you can take `$app` out of the `app()` scope and access it like so:

```php
$my_prefix_app = null;
function app() {
	

	if ( null === $app ) {

		// Create the app and go!
		$my_prefix_app = new App( __FILE__ );

		// Attach our other classes.
		$my_prefix_app->attach();

		// Run any hooks.
		$my_prefix_app->hooks();
	}

	return $my_prefix_app;
}
```

Notice how `$app` now became `$my_prefix_app` which you can now bring into functions like so:

```php
function my_prefix_function() {
	global $my_prefix_app;
	$my_prefix_app->version();
}
```

In most cases this is not necessary, but, again, in some cases you may want to use this method.
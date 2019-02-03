First you'll want to install wpkickstart using `wp`:

```bash
wp plugin install "https://github.com/aubreypwd/wpkickstart/releases/download/2.0.0/wpkickstart.zip"
```

Next, you'll want to activate the plugin:

```bash
wp plugin activate wpkickstart
```

Lastly, you'll want to run:

```bash
wp kickstart build
```

This will prompt you for some information, and once supplied, will re-build wpkickstart for use as your plugin.

## Via cloning the repo

If you clone the repository, you can still run `wp kickstart build` but you will first need to run `composer install` and you will need to manually remove `.git*` files, etc.
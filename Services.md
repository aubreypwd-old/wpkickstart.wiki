A service is meant to be a _unique_ feature of your plugin. But is _not_ a [component](https://github.com/aubreypwd/wpkickstart/wiki/Components) but will use components to do what it needs. A service is also a group of things to accomplish the feature, meaning a service folder might have a few classes, Javascript, and CSS.

## Creating a Service

Just make a folder in `services/` like `services/my-service` and add a `class-my-service.php` ([see autoloading](https://github.com/aubreypwd/wpkickstart/wiki/Autoloading)) that looks like:

```php
<?php

namespace YourCompanyName\YourPluginName;

class My_Service {

    public function hooks() {
    }

    public function run() {
    }
}
```

Now go find [class-app.php](http://github.com/aubreypwd/wpkickstart/app/class-app.php) and find `attach_services` method and add e.g. the following:

```php
$this->my_service = new Example_Service();
```

This will attach the service to your `app()` and you can access it with `app()->my_service` from other services loaded this same way. All your services can talk to each other this way and it's not wrong to build dependencies between your services this way but it is suggested to keep dependencies to a minimum.
 
Note that your service's [class file will be autoloaded](https://github.com/aubreypwd/wpkickstart/wiki/Autoloading) and will now have it's `run`, `hooks`, and `deactivate_plugin` methods run automatically if the contain these methods.

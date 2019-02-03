# What is a component?

A component is _not_ a feature of your project but _is_ a tool that your feature(s) uses. In fact it may be a tool that many features on many plugins use over and over such as our [cli](https://github.com/aubreypwd/wpkickstart/components/cli/class-cli.php) component which I've personally used in many projects where we build a CLI command.

Note that the `cli` component is used by the [replace-cli](https://github.com/aubreypwd/wpkickstart/services/replace-cli/class-replace-cli.php) [service](https://github.com/aubreypwd/wpkickstart/wiki/Services) as are many of the other [components](https://github.com/aubreypwd/wpkickstart/components).

# Creating a component

All components start off with a folder in the `components/` directory, e.g. `my-component/`. You then create a `class-my-component.php` ([see autoloading](https://github.com/aubreypwd/wpkickstart/wiki/Autoloading)) file that has a class in it like:

```php
<?php

namespace MyCompanyNameSpace\My_Component;

class My_Component {
	public function get_value() {
		return 'My Value';
	}
}
```

Now that component is available anywhere you create a `new \MyCompanyNameSpace\My_Component\My_Component()` and `components/class-my-component.php` is [autoloaded automatically](https://github.com/aubreypwd/wpkickstart/wiki/Autoloading).

Note, since your component has it's own folder, it can have it's own Javascript, CSS, libraries, and even other classes.

# Using a component

The below service attaches a component to itself for use.

```php
<?php

namespace YourCompanyName\YourPluginName;

class My_Service {

    // Not it's public for the example below for access.
    public $my_component;

    public function __construct() {

        // Note that the full namespace is used since components are not namespaced with your project (intentionally) for mobility.
        $this->my_component = new \MyCompanyNameSpace\My_Component\My_Component();
    }

    public function hooks() {
        ...
    }

    public function run() {
        $value = $this->my_component->get_value();
    }
}
```

## Accessing a component from another service using `app()`:

```php
<?php

namespace YourCompanyName\YourPluginName;

class My_Other_Service {

    public function __construct() {
        ...
    }

    public function hooks() {
        ...
    }

    public function run() {
        $value = app()->my_service->my_component->get_value();
    }
}
```
The [`App`'s](https://github.com/aubreypwd/wpkickstart/app/class-app.php) autoloader takes in a class name like:

`new My_Class_Name()` and converts it to e.g. `my-class-name` and looks for a file named `class-my-class-name.php` in `app/my-class-name/`, `components/my-class-name/`, and `services/my-class-name/` folders.

So, if you have a file in `components/my-class-name/my-class-name.php` the above `new My_Class()` will find it there. Or if you have a file in `services/my-class-name/my-class-name.php` and you create a `new Service\My_Class()` it will autoload that file.

The key to autoloading it to put a class e.g. `class-my-class-name.php` in a folder calleed `class-name/` somewhere in the above folders and it will find it.
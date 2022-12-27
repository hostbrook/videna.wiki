# Basic usage

Views contain the HTML served by your application, and serve as a convenient method of separating your controller and domain logic from your presentation logic. Views are stored in the `App/Views/` directory and structure of this directory can be organized by your needs.

A simple view looks like this:

````
<!-- View stored in /App/Views/hello.php -->

<html>
    <body>
        <h1>Hello, <?= $name ?></h1>
    </body>
</html>
````

And to start to use it add file `hello.php` into the registered routes list, for example:

````
use \Videna\Core\Route;
...

Route::view('/hello', 'hello.php');
````

If call controller/action, you must to set what view needs to be shown using the static property `View::$show`, for example:

````
use \Videna\Core\View;
...

View::$show = 'hello.php';
````


# Layouts

If you want to split view on parts (for example: header, footer, menu, etc.) and include them into main view, you can use PHP function `include` and constant `PATH_VIEWS` that contains path to the folder `\App\Views\`.

For example, let's create the next folder structure:

````
\App\Views\
          \inc\header.php
          \inc\footer.php
          \index.php
````
With this structure you can connect files `header` and `footer` in the file `index.php`:

````
<?php include PATH_VIEWS . 'inc/header.php' ?>

<!-- CONTENT index.php -->
<p>Some content</p>
<!-- END CONTENT index.php -->

<?php include PATH_VIEWS . 'inc/footer.php' ?>
````

> _Note_. Do not forget to add file `index.php` into the registered routes list, for example:
> ````
> use \Videna\Core\Route;
> ...
>
> Route::view('/home', 'index.php');
>````


# Passing Data To Views

## Default passed data

The next data are passed into the each view by default:

**$view: object**
````
\\ Provide view title to tag <meta> from language file:
<?= $view->title ?>
\\ Provide view description to tag <meta> from language file:
<?= $view->description ?>
\\ Provide view locale:
<?= $view->lang ?>
````

**$user: object**
````
\\ provides user data; by default - data from the table 'users', for example:
<?= $user->account ?>
````

**$route: object**
````
\\ provides current route data, for example, the route name:
<?= $route->name ?>
````

**$_: array**
````
\\ provides data from language files, for example
<?= $_['lead text'] ?>
````

**$config: array**
````
\\ provides data from config file, for example:
<?= $config['default language'] ?>
````

## Passing custom data

You can pass into the view any variables, arrays or objects. For that use static method `View::set()` in the controller.

_Example._

````
View::set([
    // pass single parameter:
    'param' => $someVariable,
    // pass array:
    'arr' => ['key' => 'value'],
    // pass object:
    'obj1' => (object)['key' => 'value'],
    'obj2' => UserSettings::getAll()
]);
````
with the code above you can retrieve data in the view:

````
<?= $param ?>
<?= $arr['key'] ?>
<?= obj1->key ?>
<?= obj2->property ?>
```` 


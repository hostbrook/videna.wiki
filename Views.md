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
<?= $_['default language'] ?>
````

## Passing custom data

You can pass into the view any variables, arrays or objects. For that use static method `View::set` in the controller.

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


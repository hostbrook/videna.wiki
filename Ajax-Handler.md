# Basic usage

A simple AJAX request looks like this:

````
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script>
$.ajax({
    url: "/ajax-test",
    data: {param: 'test'}
    dataType: 'json',
    success: function(data) {
       // Response from server has been received.
       console.log(data);
    }
});
</script>
````

And to handle this request:

1. Add URL into the registered routes list, for example:

````
use \Videna\Core\Route;
...

Route::add('/ajax-test', 'Ajax@Test');
````

2. Add a controller `Ajax.php` to folder `/App/Controllers/`

````
namespace App\Controllers;

use \Videna\Core\Router;

class Ajax extends \Videna\Controllers\AjaxHandler
{
    public function actionTest()
    {
        Log::add('Param: ' . Router::get('param'));
    }
}
````

# Load a simple view

if you need simply load a view via AJAX and no controller is required, you can use static method `Route::view`.

_Example_ of HTML file:
````
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script>
$.ajax({
    url: "/ajax/show-html",
    dataType: 'json',
    success: function(data) {
       $('div.html').html(data.view);
    }
});
</script>
````

_Example_ of `routes.php` file:

````
use \Videna\Core\Route;
...

Route::view('/ajax-test', 'ajax/show.html');
````
With this way the view from file `/App/Views/ajax/show.html` will be passed in the property `data.view` of AJAX response.


# Handle request errors

You can use provided Videna script `videna-ajax.js` that helps you to catch errors and handle error description output.

_Example 1:_ Output errors in the browser console:

````
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script src="/js/videna-ajax.js"></script>
<script>
$.ajax({
    url: "/ajax/privacy-policy",
    dataType: 'json',

    success: function(data) {
       // Response from server has been received.
       $('div.html-body').html(data.view);
       $('span#text-body').text(data.text);
    },

    error: function(jqXHR, textStatus, errorThrown) {
        // If an error occurred during Ajax request
        // see browser's terminal for error description
        jqXHRErrorHandler(jqXHR);
    }
});
</script>
````

_Example 2:_ Catch errors and output description in the browser console:

````
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script src="/js/videna-ajax.js"></script>
<script>
$.ajax({
    url: "/ajax/social-login",
    data: {userData: userData},

    success: function(data) {
        // Response from server has been received.

        if ( data = validResponse(data) ) {
            // received 'data' is in JSON format and 'data.response = 200'
            ...
        } else {
            // received 'data' is not in JSON format or 'data.response != 200'
            // See browser's terminal for error description
        }
    },

    error: function(jqXHR, textStatus, errorThrown) {
        // If an error occurred during Ajax request
        // see browser's terminal for error description
        jqXHRErrorHandler(jqXHR);
    }

});
</script>
````

# Passing data to JS script

## Default passed data

Any data returned from Videna framework with the AJAX request are in JSON format. By default, three properties are always returned:

- property `.response` contains server's response code number.
- property `.status` contains server's response state `200 OK` or an error state.
- property `.view` may contain:
    - rendered view (for a quick access via route, see below), or:
    - HTML with error full description (in case server error), or
    - `null` (if neither error occurred nor view not provided).

_Example:_ 

````
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script src="/js/videna-ajax.js"></script>
<script>
$.ajax({
    url: "/ajax/privacy-policy",
    dataType: 'json',
    success: function(data) {
       $('section#view').html(data.view);
       console.log(data.response);
       console.log(data.status);
    }
});
</script>
````


## Passing custom data

To set any data that needs to be passed from the controller back to JS script use the static method `View::set()`. 

_Example:_

````
namespace App\Controllers;

use \Videna\Core\View;

class Ajax extends \Videna\Controllers\AjaxHandler
{
    public function actionTest()
    {
        View::set([
            'text' => 'Text test phrase',
            'html' => '<p>Text test phrase</p>',
            'bool' => true,
            'num' => 100
        ]);

        // Put in 'view' the view '/App/Views/ajax/test-view.php':
        View::$show = 'ajax/test-view.php';
    }
}
````

Also, you can pass HTML view through a parameter, for example:
````
$data = [ 'var1' => 'test'];
View::set([
    // View is here: '/App/Views/ajax/test-view.html':
    'view' => View::render('ajax/test-view.html', $data)
]);
````
where optional `$data` - some data that your view is required.
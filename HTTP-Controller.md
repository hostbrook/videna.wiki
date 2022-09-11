# Render a simple view

if you need simply load a view via AJAX and no controller is required, you can use the static method `Route::view`.

_Example_ of HTML file via AJAX request:
````
<div class="view"></div>
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script>
$.ajax({
    url: "/app/privacy-policy",
    dataType: 'json',
    success: function(data) {
        $('.hb-privacy-body').html(data.view);
    },
    error: function(jqXHR, textStatus, errorThrown) {
        console.error(errorThrown);
    }
});
</script>
````

_Example_ of HTML file via JavaScript FETCH:
```
const getModalBody = async () => {
    try {
        const response = await fetch('/app/privacy-policy');
        if (response.ok) {
            const html = await response.text();
            document.getElementById('privacy-body').innerHTML = html;
        }
    }
    catch (error) {
        console.log(error);
    }
}

getModalBody();
```

_Example_ of `routes.php` file:

````
use \Videna\Core\Route;
...

Route::view('/app/privacy-policy', 'app/privacy-policy.html');
````
In this way, the view from file `/App/Views/app/privacy-policy.html` will be passed in the property `data.view` of AJAX response.

> _Note:_ Since we used a 'GET' request, a CSRF token is not required.


# Passing data from application

## Default passed data

Any data returned from Videna application are in JSON format. By default, three properties are always returned:

- property `.response` contains server's response code number.
- property `.status` contains server's response state `200 OK` or an error state.
- property `.view` may contain:
    - rendered view (for a quick HTML loading via `Route::View()`), or:
    - HTML with error full description (in case of server error), or
    - `null` (if neither error occurred nor view not provided).

_Example:_ 

````
<div id="view"></div>
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script src="/js/videna-ajax.js"></script>
<script>
$.ajax({
    url: "/ajax/privacy-policy",
    dataType: 'json',
    success: function(data) {
       $('div#view').html(data.view);
       console.log(data.response);
       console.log(data.status);
    }
});
</script>
````


## Passing custom data

You can set data in the controller to pass them back to JS, using the static method `View::set()`. 

_Example:_

````
namespace App\Controllers;

use \Videna\Core\View;

class ApiTasks extends \Videna\Controllers\AppController
{
    public function actionTest()
    {
        View::set([
            'text' => 'Text test phrase',
            'html' => '<p>Text test phrase</p>',
            'bool' => true,
            'num' => 100
        ]);
    }
}
````

Also, you can pass HTML view through a parameter, for example:
````
$data = [ 'var1' => 'test'];
View::set([
    // View is here: '/App/Views/ajax/test-view.php':
    'view' => View::render('ajax/test-view.php', $data)
]);
````
where optional `$data` - some data that your view is required.
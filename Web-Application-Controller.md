# Basic usage

## Request via JS FETCH (GET):

_HTML/JavaScript file_:
````
<div id="privacy-body"></div>
...
const getModalBody = async () => {
    try {
        const response = await fetch('/webapp/privacy-policy');
        if (response.ok) {
            const jsonResponse = await response.json();
            document.getElementById('privacy-body').innerHTML = jsonResponse.view;
        }
    }
    catch (error) {
        console.log(error);
    }
}

getModalBody();
````

_Routes list (/App/configs/routes.php)_:

````
use \Videna\Core\Route;
...

Route::get('/webapp/privacy-policy', 'WebApp@GetPolicy');
````

_Controller (/App/Controllers/WebApp.php)_:
````
namespace App\Controllers;

use \Videna\Core\View;

class WebApp extends \Videna\Controllers\AppController
{
    public function actionGetPolicy()
    {
        View::set(['view' => View::render('/webapp/privacy-policy.html')]);
    }
}
````

> In this case, the view from file `/App/Views/webapp/privacy-policy.html` will be passed in the property `data.view` of AJAX response.

## Request via JS FETCH (POST):

````
async function SignInUser(user) {

    user.crsf_token = document.querySelector('meta[name="csrf_token"]').getAttribute("content");
    let data = {
      "csrf_token": "<?= $csrf->token ?>",
      "email": "user@email.com"
    }

    try {
        const response = await fetch("/app/login", {
            method: 'POST',
            body: JSON.stringify(data),
            headers: {
                'Content-type': 'application/json'
            }
        });

        if(response.ok) {
            
            const jsonResponse = await response.json();
            if (jsonResponse.response != 200) throw Error(jsonResponse.status);

            // User logged-in...

        }
    } catch (error) {
        console.log(error);
    }
}
````
_Routes list (/App/configs/routes.php)_:

````
use \Videna\Core\Route;
...

Route::add('/app/privacy-policy', 'WebAppx@ShowPol');
````

## Request via AJAX (GET):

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

class Ajax extends \Videna\Controllers\AppController
{
    public function actionTest()
    {
        Log::add('Param: ' . Router::get('param'));
    }
}
````

# Load a simple view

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
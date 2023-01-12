# Basic usage

With controllers, you can provide the custom logic of your application.
Videna framework provides four pre-cooked controllers that can be parents for your custom controllers:
- HTTP controller `\Videna\Controllers\HttpController` handles HTTP `POST` and `GET` requests to provide static and dynamic pages.
- Application controller `\Videna\Controllers\AppController` handles requests to provide RESTful services.
- Web API controller `\Videna\Controllers\ApiController` handles requests to provide API.
- Cron job controller `\Videna\Controllers\CronJob` is responsible for cron jobs via command line or HTTP requests (test mode).


# HTTP Controller

HTTP controller `\Videna\Controllers\HttpController` handles HTTP requests to provide static and dynamic pages.
- handles 'POST' and 'GET' request methods;
- for 'POST' method provides CSRF protection via double submit cookies pattern;
- automatically provides a synchronizer token pattern for each active user session.

## Render a simple view

if you need simply load a view and no controller is required, you can use the static method `Route::view`.

_Example_ of `routes.php` file:

````
use \Videna\Core\Route;
...

Route::view('/about', 'about.html');
````
In this way, the view from file `/App/Views/about.html` will be provided by the framework to browser.


# Web Application Controller

Application controller `\Videna\Controllers\AppController` handles requests to provide RESTful services.
- handles 'POST', 'GET', 'PUT', DELETE and 'PATCH' requests methods;
- return data in JSON format;
- provides CSRF protection via double submit cookies pattern;
- automatically provides a synchronizer token pattern for each active user session.


## Request via JS FETCH (GET):

_HTML/JavaScript file_:
````
<div id="privacy-body"></div>
...
<script>
const getModalBody = async () => {
    try {
        const response = await fetch('/webapp/privacy-policy');
        if (response.ok) {
            const jsonResponse = await response.json();
            document.getElementById('privacy-body').innerHTML = jsonResponse.html;
        }
    }
    catch (error) {
        console.log(error);
    }
}
getModalBody();
</script>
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
        View::set(['html' => View::render('/webapp/privacy-policy.html')]);
    }
}
````

> In the example above, the view from file `/App/Views/webapp/privacy-policy.html` will be passed in the property `.html` of the framework response in JSON format.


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


# Passing data from application

## Default passed data

Any data returned from Videna application are in JSON format. By default, two properties are always returned:

- property `.statusCode` contains the server's response status code number.
- property `.response` contains the server's response state `200 OK` or an error state.

_Example:_ 

````
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script src="/js/videna-ajax.js"></script>
<script>
$.ajax({
    url: "/ajax/privacy-policy",
    dataType: 'json',
    success: function(data) {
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
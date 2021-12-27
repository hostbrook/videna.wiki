## Ajax request example

You can use provided Videna script `videna-ajax.js` that help you to catch errors and handle error description output.

Any data returned from server should be in JSON format, by default two properties always returned:

````
success: function(data) {
    console.log(data.response); // contains server's response code
    console.log(data.state); // contains server's state or error description
}
````

_Example 1:_ Output errors in browser console:

````
<script src="/js/videna-ajax.js"></script>

$.ajax({
    url: "/ajax/get-privacy-policy",
    dataType: 'json',

    success: function(data) {
       // Response from server has been received.
       $('div.html-body').html(data.html);
       $('span#text-body').text(data.text);
    },

    error: function(jqXHR, textStatus, errorThrown) {
        // If an error occurred during Ajax request
        // see browser's terminal for error description
        jqXHRErrorHandler(jqXHR);
    }
});
````

_Example 2:_ Catch errors and output description in browser console:

````
<script src="/js/videna-ajax.js"></script>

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
````

To set `data.text` or `data.html` use static method `View::set()` in the controller:

_Example:_

````
namespace App\Controllers;

use \Videna\Core\View;

class Ajax extends \Videna\Controllers\AjaxHandler
{
    public function actionGetPrivacyPolicy()
    {
        View::set([
            'text' => 'Text test phrase: user account: ' . User::get('account') . ', user language: ' . View::get('lang')
        ]);

        // Put in 'html' the view '/Ajax/test.php':
        View::$show = '/ajax/privacy.php';
    }
}
````
We made routing as simple as possible with the shortest way of routes declaration.
All what you need is register all routes at the file `/App/configs/routes.php`.

## View Routes

If your route only needs to return a view (for example, a static page), you may use the `Route::view` method:

```
Route::view(string $url_template, string $path): object
```
Here:
- `url_template` is URL template
- `path` is path to the View, relatively from application `/App/` folder. Extension `.php` added automatically.

Example:
```
Route::view('/home', 'index');
```

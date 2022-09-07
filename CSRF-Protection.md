# Preventing CSRF Requests

Videna framework uses two types of Cross-Site Request Forgery (CSRF) protection:

- synchronizer token pattern - framework automatically generates a "token" for each active user session.
- double submit cookies pattern - framework automatically generates a "csrf_token" for each request.

## How to use

For each request where parameters should be sent to the server you need to use one of the next options to provide "csrf_token":

- **Add token parameter in GET request:**
```
"csrf_token=<?= $csrf->token ?>"
```

- **Add a hidden 'input' field in the HTML form for POST requests:**
```
<input type="hidden" name="csrf_token" value="<?= $csrf->token ?>">
```
or simply:
```
<?= $csrf->input ?>
```
- **Add JSON property in data request:**
```
data: {
    "csrf_token": "<?= $csrf->input ?>"
}
```
or simply:
```
data: {
    <?= $csrf->json ?>
}
```

## Store token in META tag

You could, for example, store the token in an HTML meta tag:
```
<meta name="csrf_token" content="<?= $csrf->token ?>">
```
or simply:
```
<?= $crsf->meta ?>
```

To get token value from the META tag you can use, for example, the next way:
```
const csrf_token = document.querySelector('meta[name="csrf_token"]').getAttribute("content");
```
or with jQuery:
```
const csrf_token = $('meta[name="csrf-token"]').attr('content');
```
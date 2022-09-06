# Preventing CSRF Requests

Videna framework uses two types of Cross-Site Request Forgery (CSRF) protection:

- synchronizer token pattern - framework automatically generates a "token" for each active user session.
- double submit cookies pattern - framework automatically generates a "csrf_token" for each request.

# How to use

For each request where parameters are sent to the server you need to useone of the next option to provide  "csrf_token":

## Use token:
```
$csrf->token = <?= $csrf->token ?>
```

## Add hidden 'input' field in form:
```
<input type="hidden" name="csrf_token" value="<?= $csrf->token ?>">
```
or simply:
```
<?= $csrf->input ?>
```
## Add JSON property in data request:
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

# Store token in META tag

You could, for example, store the token in an HTML meta tag:
```
<meta name="csrf_token" content="<?= $csrf->token ?>">
```
or simply:
```
<?= $crsf->meta ?>
```

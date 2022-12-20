## Installation with demo website

Via Composer, install the Videna demo project in the folder that is **above** your future project root directory:
```shell
composer create-project hostbrook/videna project_name
```
The command above will:
- create 'project_name' folder (if it does not exist);
- upload Videna demo project at the folder 'project_name';
- install all required dependencies.

_Note: the 'project_name' folder is a project root, but you need to setup at your hosting the Document Root: 'project_name'/public/_

Next, go to the project directory and update all required dependencies:
```shell
composer update
npm update
npx mix
```

## Configure work environment

The next step right after installation is a configuration of your application. All configuration files are in the folder `/App/configs/`:

- `/configs/app.config.php` - main application config file. Here you can override some framework settings and add your own settings. You can get access to any setting from this file using static class `Config`:
```
Config::get(string $setting):string|int|bool
```

- `/configs/env.localhost.example.php` and `/configs/env.production.example.php` are examples of file `env.php` with general application environment You need to create own file `env.php` for each your application environment (at localhost, at hosting, etc.) and set all settings specifically for the each of them.settings. You need to create own file `env.php` at all your eviroment (localhost, hosting, etc.) and set all settings. More about that read in section 'Configure work environment'

- `/configs/mail.config.php` - PHPMailer configuration file with email and mail server settings. 

- `/configs/routes.php` - this file should contain all registered routes of your application. More about that read in the section 'Routing'


## Updating framework

Whenever there is a new release of Videna framework, then from the command line in your **project root**:

```shell
composer update
```
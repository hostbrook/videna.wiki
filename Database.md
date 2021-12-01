# Set up database

If your application requires to work database you need to set up it first. For that, open enviroment file `/App/configs/env.php` and add settings:
```shell
define('USE_DB', true);
define('DB_NAME', '<DB Name>');
define('DB_USER', '<DB Username>');
define('DB_PASSWORD', 'DB Password');
define('DB_HOST', 'localhost');
```
There are minimum two tables is required for correct work of the Videna framework. You can easly create them by the SQL below:
```shell
CREATE TABLE `videna`.`users` ( `id` INT UNSIGNED NOT NULL AUTO_INCREMENT , `name` VARCHAR(100) NOT NULL, `last_name` VARCHAR(100) NOT NULL DEFAULT '' , `email` VARCHAR(100) NOT NULL , `account` TINYINT UNSIGNED NOT NULL DEFAULT '100' , `lang` VARCHAR(2) NOT NULL , `date` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP , PRIMARY KEY (`id`)) ENGINE = InnoDB;

CREATE TABLE `videna`.`tokens` ( `id` INT UNSIGNED NOT NULL AUTO_INCREMENT , `user_id` INT UNSIGNED NOT NULL , `public_key` VARCHAR(100) NOT NULL , `private_key` VARCHAR(100) NOT NULL , `expires` INT UNSIGNED NOT NULL DEFAULT '0' , `date` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP , PRIMARY KEY (`id`)) ENGINE = InnoDB;
```
And the last step is creating Administrator, the user record with account setting 200:
```shell
INSERT INTO `users` (`name`, `last_name`, `email`, `account`, `lang`) VALUES ('Name', 'LastName', 'admin.email@domain.com', '200', 'en');
```
That's it!
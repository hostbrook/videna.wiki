# Set up database

If your application requires to work with a database you need to set up it first. For that, open enviroment file `/App/configs/env.php` and add all required settings:
```shell
define('USE_DB', true);
define('DB_NAME', '<DB Name>');
define('DB_USER', '<DB Username>');
define('DB_PASSWORD', 'DB Password');
define('DB_HOST', 'localhost');
```
There is a minimum of two tables is required for the correct work of the Videna framework. You can easily create them by the SQL below:
```shell
CREATE TABLE `videna`.`users` ( `id` INT UNSIGNED NOT NULL AUTO_INCREMENT , `name` VARCHAR(100) NOT NULL, `last_name` VARCHAR(100) NOT NULL DEFAULT '' , `email` VARCHAR(100) NOT NULL , `account` TINYINT UNSIGNED NOT NULL DEFAULT '100' , `lang` VARCHAR(2) NOT NULL , `date` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP , PRIMARY KEY (`id`)) ENGINE = InnoDB;

CREATE TABLE `videna`.`tokens` ( `id` INT UNSIGNED NOT NULL AUTO_INCREMENT , `user_id` INT UNSIGNED NOT NULL , `public_key` VARCHAR(100) NOT NULL , `private_key` VARCHAR(100) NOT NULL , `expires` INT UNSIGNED NOT NULL DEFAULT '0' , `date` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP , PRIMARY KEY (`id`)) ENGINE = InnoDB;
```
Next, create an Administrator, the record in table `users` with account setting 200:
```shell
INSERT INTO `users` (`name`, `last_name`, `email`, `account`, `lang`) VALUES ('Name', 'LastName', 'admin.email@domain.com', '200', 'en');
```
# Work process
Now, you can create custom application models. Place your application models in the folder `\App\Models\` and extend from class `Database`.
Example of the application model `Settings` that works with table `settings`:
```shell
namespace App\Models;

use \Videna\Models\Database;

class Settings extends Database
{
    public static function getSettingsById($id) {
        // Connect to Database:
        $db = static::getDB();
        // Prepare query:
        $sql = 'SELECT * FROM settings WHERE id = :id LIMIT 1';
        $stmt = $db->prepare($sql);
        // Execute statement and return record:
        $stmt->execute($id);
        return $stmt->fetch();
    }
}
```

# Pre-cooked SQL
For any of your application models, you can use pre-cooked SQL requests.
```shell

```


# RAW SQL
Videna's database architecture allows for the use of PDO parameter binding, which protects your queries from potential SQL attacks.
To use RAW SQL requests, use namespace:
```shell
use \Videna\Models\DB;
```
## Raw call to the database
Use it for a SQL statement that does not require to return values.
Example:
```shell
DB::query('DROP TABLE users');
```
## RAW select
Raw SELECT records from database using PDO placeholders; returns an array with all records.
Example:
```shell
$users = DB::select(
    'SELECT * FROM users WHERE account = :account', 
    ['account' => 100]
);
```
## RAW insert
Raw INSERT of records into database using PDO placeholders; returns last added record ID.
Example:
```shell
$users = DB::insert(
    'INSERT INTO `users` (name, email) VALUES (:name, :email)',
    ['name' => 'John Doe', 'email' => 'john.doe@domain.com']
);
```
## RAW update
Raw UPDATE of records in database using PDO placeholders; returns a number of rows affected by the SQL statement.
Example:
```shell
$users = DB::update(
    'UPDATE users SET email = :email WHERE id = :id',
    ['id' => 123, 'email' => 'john.doe@domain.com']
);
```
## RAW delete
Raw DELETE of records from database using PDO placeholders; returns a number of rows affected by the SQL statement.
Example:
```shell
$users = DB::delete(
    'DELETE FROM users WHERE id = :id',
    ['id' => 123]
);
```
\Videna\Models\Users;
```
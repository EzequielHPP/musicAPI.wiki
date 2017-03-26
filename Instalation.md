## Instalation

Make sure that the following folder exists:
```
<instalation dir>/bootstrap/cache
```


Install the NPM packages from the root of your project
```
npm install
```


Install all the required libraries from Composer
```
composer install
```


Generate the Auto-load file
```
composer dump-autoload -o
```


To make the project connect to you local DB you need to create your `.env` file on the root of your project and fill with the required values.

You can copy the `.env.example` and rename it to `.env` and then change the `DB_` values to match your local machine DB.
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=<database name>
DB_USERNAME=<database username>
DB_PASSWORD=<database password>
DB_SOCKET=<full path to the socket if required>
```

Generate an Artisan Key
```
php artisan key:generate
```


Generate all the tables of the Project.
but you can import the DB Dump in the `music_api_2017-03-26.sql.gz` file.
```
php artisan migrate
```


If you want to seed the DB with data run the following command
```
php artisan db:seed
```

If the DB was imported then these are the login details:
```
Email:  api@musicapi.com
 Pass:  musicapi
```
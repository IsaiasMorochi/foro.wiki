## Dependencias

Descarga las traducciones a español desde el repositorio de [GitHub Laravel-lang](https://github.com/caouecs/Laravel-lang) y configura la clave locale en el archivo config/app.php

Instala dos paquetes de terceros que usaremos en la aplicación:
* [GitHub StydeNet](https://github.com/StydeNet/html)
* [GitHub Laravel-Markdown](https://github.com/GrahamCampbell/Laravel-Markdown)

En Styde, tenemos una serie de tutoriales relacionados al paquete [GitHub stydehtml](https://styde.net/tag/stydehtml/), para su instalación y configuración puedes consultar: Instalación del paquete  [GitHub Instalacion](https://styde.net/instalacion-del-paquete-styde-html/)

## Configuracion de Entorno de Pruebas
1. En config/database.php añadimos la configuracion de base de datos para las pruebas automatizadas.
```php
      'mysql_tests' => [
            'driver' => 'mysql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE_TESTS', 'foro_tests'),
            'username' => env('DB_USERNAME', 'root'),
            'password' => env('DB_PASSWORD', ''),
            'unix_socket' => env('DB_SOCKET', ''),
            'charset' => 'utf8mb4',
            'collation' => 'utf8mb4_unicode_ci',
            'prefix' => '',
            'prefix_indexes' => true,
            'strict' => true,
            'engine' => null,
        ],
```
2. Creamos la base de datos foro_tests y en phpunit.xml configuramos para que las pruebas se ejecuten con la BD de pruebas correcta, añadiendo  <env name="DB_CONNECTION" value="mysql_tests"/> .

```xml
   <php>
        <env name="APP_ENV" value="testing"/>
        <env name="BCRYPT_ROUNDS" value="4"/>
        <env name="CACHE_DRIVER" value="array"/>
        <env name="MAIL_DRIVER" value="array"/>
        <env name="SESSION_DRIVER" value="array"/>
        <env name="QUEUE_CONNECTION" value="sync"/>
        <env name="SESSION_DRIVER" value="array"/>
        **<env name="DB_CONNECTION" value="mysql_tests"/>**
    </php>
```
3. Configuramos el grupo de rutas se encuentra configurado en el archivo /app/Providers/RouteServiceProvider.php
```php
    protected function mapApiRoutes()
    {
        Route::group([
            'middleware' => 'api',
            'namespace' => $this->namespace,
            'prefix' => 'api',
        ], function ($router) {
            require base_path('routes/api.php');
        });
    }
```
4. Integracion continua con CODESHIP [CodeShip](https://app.codeship.com)


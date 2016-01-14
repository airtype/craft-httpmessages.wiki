First, ensure that `craft/config/httpmessages.php` exists. All routes that need to utilize Http Messages will be defined in this file.

#### Example Configuration
```php
<?php

return [

    'routes' => [

        '/path/to/endpoint/a' => [
            'GET' => [
                ['middlewareA']
            ],
        ],

        '/path/to/endpoint/b' => [
            'default' => ['middlewareB', 'middlewareC'],
            'GET' => [
                ['middlewareA']
            ],
        ],

    ],

];
```
### Routes
The `routes` key of the config array should be an array of associative arrays. Each associative array key will define the pattern of a route that will be registered. Below is the configuration of a single route.

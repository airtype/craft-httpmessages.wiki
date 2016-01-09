Ensure that `craft/config/httpmessages.php` exists.

### Routes
Consider the following example:

```php
<?php

return [

    'routes' => [
        [
            'pattern' => '/some/path',
            'methods' => [
                'GET' => [
                    'middleware' => [],
                ],
                'POST' => [
                    'middleware' => [],
                ],
            ],
        ],
        
        [
            'pattern' => '/another/path',
            'methods' => [
                'GET' => [
                    'middleware' => [],
                ],
            ],
        ], 
    ],
    
];
```
The `routes` key of the config array should be an array of associative arrays. Each associative array will define the configuration of that route. Below is the configuration of a single route.

```php
[
    'pattern' => '/some/path',
    'methods' => [
        'GET' => [
            'middleware' => [],
        ],
        'POST' => [
            'middleware' => [
                '
            ],
        ],
    ],
],
```
The `pattern` attribute's value is used by the router to see if the requested path matches.

The `methods` attribute defines what methods are allowed for the defined pattern. Each method is defined as a key, with the value being an associative array that defines a configuration for that specific route.
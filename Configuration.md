Ensure that `craft/config/httpmessages.php` exists.

### Routes
Consider the following format:

```php
<?php

return [

    'routes' => [

        [
            'pattern' => '<uri path pattern>',
            'methods' => [
                '<http method>' => [
                    'middleware' => [
                        '<middleware handle>' => [
                            'key' => 'value',
                        ]
                    ],
                ],
            ],
        ],

    ],
    
];
```
The `routes` key of the config array should be an array of associative arrays. Each associative array will define the configuration of that route. Below is the configuration of a single route.

```php
[
    'pattern' => '<uri path pattern>',
    'methods' => [
        '<http method>' => [
            'middleware' => [
                '<middleware handle>' => [
                    '<config key>' => '<config value>',
                ],
            ],
        ],
    ],
],
```
The `pattern` attribute's value is used by the router to see if the requested path matches.

The `methods` attribute defines what methods are allowed for the defined pattern. Each method is defined as a key, with the value being an associative array that defines a configuration for that specific route.

The middleware will be executed in the order of the middleware configurations found in the `middleware` key. Each middleware should also have an associative assigned to it's `<middleware handle>`. This array will act as a config specific to that middleware. 


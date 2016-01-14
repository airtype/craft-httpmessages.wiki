First, ensure that `craft/config/httpmessages.php` exists. All routes that need to utilize Http Messages will be defined in this file.

#### Example Configuration
```php
<?php

return [

    'routes' => [

        '<pattern>' => [
            '<http method>' => [
                '<middleware handle>'
            ],
        ],

    ],

];
```
##### Patterns
(todo)

##### Http Methods
(todo)

##### Middleware Handles
(todo)


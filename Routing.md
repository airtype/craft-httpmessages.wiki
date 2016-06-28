A route definition for HttpMessages can be seen below.

```php
<?php

return [
    '<pattern>' => [
        '<http verb>' => [
            <middleware>,
            <middleware>
        ],
    ],
];
```

```php
<?php

use Psr7Middlewares\Middleware;
use Craft\HttpMessages_Middleware;

return [
    '/api/user' => [
        'GET' => [
            Middleware::responseTime(),

            HttpMessages_Middleware::kernel()
                ->setController('Craft\\UserController')
                ->setMethod('index'),
        ],
    ],

    '/api/user/(?P<id>\d+)' => [
        'GET' => [
            Middleware::responseTime(),

            HttpMessages_Middleware::fractal()
                ->setTransformer('Craft\\OrderTransformer'),

            HttpMessages_Middleware::kernel()
                ->setController('Craft\\UserController')
                ->setMethod('show'),
        ],

        'POST' => [
            Middleware::responseTime(),

            HttpMessages_Middleware::csrf(),

            HttpMessages_Middleware::fractal(),

            HttpMessages_Middleware::kernel()
                ->setController('Craft\\UserController')
                ->setMethod('create'),
        ],

        'PUT' => [
            Middleware::responseTime(),

            HttpMessages_Middleware::csrf(),

            HttpMessages_Middleware::fractal(),

            HttpMessages_Middleware::kernel()
                ->setController('Craft\\UserController')
                ->setMethod('update'),
        ],

        'DELETE' => [
            Middleware::responseTime(),

            HttpMessages_Middleware::csrf(),

            HttpMessages_Middleware::fractal(),

            HttpMessages_Middleware::kernel()
                ->setController('Craft\\UserController')
                ->setMethod('delete'),
        ],

    ],

];
```

The `<pattern>` key defines the route to be targeted. It utilizes Craft's native routing patterns.

The `<http verb>` key defines 
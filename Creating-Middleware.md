Each middleware for Http Messages is installed by a separate Craft plugin. This plugin is responsible for registering the middleware handle and the middleware class.

#### Registering the Middleware Handle
Registering the middleware handle lets the Http Message plugin know which middleware config to pull from the stack of middleware defined for a matched route.

```php
/**
 * Register Http Messages Middleware Handle
 *
 * @return string Middleware Handle
 */
public function registerHttpMessagesMiddlewareHandle()
{
    return 'myMiddleware';
}
```

```php
/**
 * Register Http Messages Middleware Class
 *
 * @return string Middleware Class
 */
public function registerHttpMessagesMiddlewareClass()
{
    return '\\MyNamespace\\Middleware\\MyMiddleware';
}
```

#### Creating the Middleware Class
To create a middleware, create a class using the basic template below and ensure that this class gets some somehow, usually in a via your custom middleware plugin class.

Remember that a middleware has two responsibilities:
1. Call the next middleware, passing the Request and Response objects to it.
2. Return a Response object.

```php
<?php
namespace MyNamespace\Middleware;

use HttpMessages\Http\CraftRequest as Request;
use HttpMessages\Http\CraftResponse as Response;

class MyMiddleware
{
    /**
     * Invoke
     *
     * @return Response Response
     */
    public function __invoke(Request $request, Response $response, callable $next)
    {
        // Do something

        $response = $next($request, $response);

        // Do something

        return $response;
    }

}
```
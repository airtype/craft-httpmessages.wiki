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
    return '\\HttpMessagesCommerceMiddleware\\Middleware\\CommerceMiddleware';
}
```
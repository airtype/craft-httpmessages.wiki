This plugin does not utilize Yii's built in router. At one point it did, but the router for Yii 1 proved to a bit cumbersome for this application. Instead, this plugin utilizes [Route] (http://route.thephpleague.com/).

When the plugin is initialized, a `CraftRequest` and a `CraftResponse` object are created and passed to a router service.

The router service is aware of any routes that are defined in the `httpmessages.php` config file.

The router service will read the `CraftRequest` object and determine if there are any defined routes that match the current request. If there is a match, the router service will then pass the `CraftRequest` and `CraftResponse` to the middleware runner, which will then move the request and response from one middleware to the next. If there is not a match, then the routing service takes no action and the request is passed on to Craft to continue handling the request as it sees fit. 

After the middleware runner is done running, it will return a `CraftResponse` object. The router service then "sends" the response, writing the body of the response to the page and sending the correct headers.
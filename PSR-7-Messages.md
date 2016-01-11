#### What is PSR-7?
[PSR-7] (http://www.php-fig.org/psr/psr-7/) is an standard concerning HTTP message interfaces defined by [PHP-FIG] (http://www.php-fig.org/), a group dedicated to defining common interfaces that can be utilized by any php framework, package or project.

By utilizing request and response objects that implement these interfaces, developers have a consistent way of accessing or adding request/response properties. In addition to directly decorating these objects, developers can easily implement with a variety third-party packages that are also coded to these interfaces. [Route] (http://route.thephpleague.com/) and [Relay] (http://relayphp.com) are two such packages that are also included in this plugin.

#### What are messages?
Consider a postal courier. A courier is responsible for facilitating the transfer of letters. A letter could be an invitation to an event. Another letter could be the response to an invitation.

In this analogy, HTTP is like the postal courier. HTTP is responsible for delivering HTTP messages, much like the courier delivering letters. There can be a variety of message types. There can be requests, responses, or even specific types of requests or responses.

PSR-7 aims consider any form of communication a message. Requests and responses are two types of messages. Message types can also be extended. For example, a server request is a particular type of request.

This plugin creates base `Request`, `ServerRequest` and `Response` objects that implement the PSR-7 interfaces. In addition, this plugin extends a `ServerRequest` as a `CraftRequest`, adding Craft specific properties to the `ServerRequest` object. Likewise, the `Response` object is also extended as a `CraftResponse` object.

#### Understanding Message Immutability
Since `CraftRequest` and `CraftResponse` objects will be manipulated, **_it is important to understand that objects that implement PSR-7 interfaces are immutable._**

Consider the following basic code examples, while paying particular attention to how property `some_property` is defined in each example.

```php
// Mutable Example
class MutableObject()
{
    protected $some_property;

    public function setSomeProperty($some_property)
    {
        $this->some_property = $some_property;
    }
}

$mutable = new MutableObject();
$mutable->setSomeProperty('some_property');
```

```php
// Immutable Example
class ImmutableObject()
{
    protected $some_property;

    public function withSomeProperty($some_property)
    {
        $new = clone $this;

        $new->some_property = $some_property;

        return $new;
    }
}

$immutable = new ImmutableObject();
$immutable = $immutable->withSomeProperty('some_property');
```

In the mutable example, the new property is being set directly on the created mutable object via the `MutableOBject::setSomeProperty()` method.

However, in the immutable example, a new object is created by cloning the existing object when `ImmutableObject::withSomeProperty()`. The property is the set on the new object, and the new object is then returned.

Because of this creation and returning of a new object, `$immutable` must be redefined in the last line of the immutable example, as opposed to simply manipulating the existing object as seen in the last line of the mutable example.

Also note the nomenclature of the methods to manipulate mutable and immutable objects. Mutable objects will utilize traditional setters where you **_set_** some property, whereas immutable objects have methods retrieve a clone of the current object **_with_** some property.

For more information as to why PSR-7 chose to implement messages as immutable value objects, have a look at the [PSR-7 meta document] (http://www.php-fig.org/psr/psr-7/meta/#why-value-objects).
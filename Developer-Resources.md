# <a name="common-pitfalls"></a>Common Pitfalls

Here are the common problems found when developing a client. Making sure that they are handled properly will ensure that changes in the server will not break the client.

* Not specifying the Accept header: The correct media type is `application/hal+json`. It is the only currently supported media type, but failure to specify it may cause the incorrect media type to be returned in the future.
* Not distinguishing between relative and absolute URIs: Relative URIs point to the **root** URL of the service, while absolute URIs should be followed as given.
* Not looking for a relation in both the `_links` and `_embedded` properties: Relations can be present as either a partial representation (embedded) or as a URI (link). How it is presented may change between requests, as the server decides which is more efficient.
* Not following the proxy pattern: Partial representations (embedded) do not contain every property / link that a resource might have, by design. Until the full representation is retrieved, no property / link can be considered `nil`.

The following problems will not break the client, but they can cause degraded communication.

* Not making use of caching: Although the API's paths are short, constantly traversing the API can result in many unnecessary requests. Following the server's caching headers can significantly cut down the number of requests and speed the client in some cases.
* Not making proper use of pagination: Whenever possible, let the server decide the default pagination parameters and follow the pagination relations for more items. If the pagination parameters need to be specified, avoid using big numbers (+100) as this will impact performance.

# <a name="libraries"></a>Libraries

Feel free to use any of the following libraries, which cover most of the major languages.

* [HAL Libraries](https://github.com/mikekelly/hal_specification/wiki/Libraries)
* [URI Templates](http://code.google.com/p/uri-templates/wiki/Implementations)

# <a name="debugging"></a>Debugging

Comming soon.
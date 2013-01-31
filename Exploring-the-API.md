# <a name="authentication"></a>Authentication

In order to authenticate requests, organizations (i.e. Wowzer accounts) can issue API keys that grant access to their data through the Wowzer. As the Wowzer API is stateless, every request should contain the Basic Auth HTTP header with the following credentials:

```
username: organization_subdomain + "." + user_email
password: api_key
```

The organization subdomain is used as the identifier, and the user email is used to identify the user for which the requests are made on behalf of. This user email must be the one that the Wowzer account is linked to. The API key is the key that the organization should provide to the application that wants to consume the API.

For the sample credentials `wowzer.developer@wowzer.com:50ca32e5a8326c0a3c000001`, the resulting header would look as follows:

```
Authorization: Basic d293emVyLmRldmVsb3BlckB3b3d6ZXIuY29tOjUwY2EzMmU1YTgzMjZjMGEzYzAwMDAwMQ==
```

# <a name="request-headers"></a>Request Headers

Along with the Authorization header, the following are also necessary:

```
Accept: application/hal+json
Content-Type: application/json
```

# <a name="getting-api-key"></a>Getting an API key

For the moment, we are manually setting up test data for parties interested in developing against the API. Please [contact us](mailto:developer@wowzer.com) to arrange this.

The API key for the production environment should be configurable by an administrative user of a Wowzer organization, as they have the ability to create and manage the organization's keys.

# <a name="hal-browser"></a>HAL Browser

All Wowzer environments have a HAL Browser set-up in order to aid development and send requests to the API. The production-environment browser can be [found here](https://api.wowzerapp.com/explorer/hal_browser.html), and the staging-environment browser can be [found here](https://api.wowzer.ws/explorer/hal_browser.html). Everything that can be done with the API can be done through this client, and all the documentation is linked through the `docs` links. Feel free to use this client as a baseline for your own implementation.

# <a name="relations-diagram"></a>Relations Diagram

A diagram of all the Wowzer-specific relations, and how they interact with each other, can be [found here](https://www.dropbox.com/s/no3d0ybg2wk7j45/relations%20diagram.png). For the complete documentation of a specific relation, please refer to the Relations section.

## <a name="linked-vs-embedded"></a>Linked vs Embedded Relations

While exploring the API and following the relations in the provided diagram, you might notice that some relations are linked and some are embedded. These are **server side** optimizations, designed to reduce the number of requests that the clients need to do to achieve the same results. However, this means that a relation that was once a link can arrive in the next request as an embedded object! How do we deal with this?

## Linked Relations

A linked relation will always point to the **full, current representation** of a resource.

## Embedded Relations

An embedded relations should always be considered a **partial representation** of a resource. Not all attributes may be included, and the representation might not be up-to-date. An embedded relation will always have a `self` link relation.

## Putting it Together

When looking for a relation, the process is as follows:

* Look for the relation in the embedded array.
* If not found, look for the relation in the links array.
* Populate the values found, lazy-load the rest.

By lazy-loading, it should be understood to use the [Hypermedia Proxy Pattern](https://secure.designinghypermediaapis.com/nodes/awjuwijyoowc), meaning that the fetching of the missing value (through the full representation, by following the relation link) should happen until it is required. This avoid unnecessary requests, and allows the server to optimize the responses dynamically. Note that although an embedded representation may not be up-to-date, they are safe to use. If the up-to-date representation is truly needed, follow the `self` link.

It is strongly recommended to [watch Jon Moore's talk](http://vimeo.com/20781278) for a demonstration of this concept.

# <a name="rest-api"></a>RESTful API

The term REST is a tricky one. Without going into details, it has been misunderstood and used to represent many different things, solidifying over the years into something different than originally intended.

The Wowzer API can be considered "RESTful"-ish. If you've worked with APIs that model state as resources, and use HTTP verbs to denote actions on said resources, you won't find much difference. We only add one more constraint, which is HATEOAS.

# <a name="hypertext"></a>Hypertext

HATEOAS, or [Hypertext As The Engine of Application State](http://martinfowler.com/articles/richardsonMaturityModel.html#level3), can be understood as following: to traverse the application, *links* which signal the *resources'* *relationships* must be followed.

In other APIs, you will find a list of URIs with their corresponding resources. Here, the only URI that you need is the *root*, which will show you all the available resources and their respective URIs.

In short: URIs will always be provided to you by the service. They *can change*, but as long as you consume them from the service, everything will work transparently.

# <a name="hal"></a>HAL Media Type

The Wowzer API serves the [JSON variant of HAL](http://stateless.co/hal_specification.html) (application/hal+json). Since JSON has no native semantics for linking, we have decided to use the HAL media type to extend it. At the time of this writing, HAL is in the [third version of its draft](http://tools.ietf.org/html/draft-kelly-json-hal-03), against which we validate our responses.

Links may be *templated*, which means they are a [URI Template (RFC6570)](http://tools.ietf.org/html/rfc6570) and must be processed before following them. There are plenty of libraries that make this straightforward, so be sure to look into the [Developer Resources](Developer-Resources) section.

An HTML+JS client pointing to a HAL-speaking server can be [found here](http://haltalk.herokuapp.com), which we wholeheartedly recommend to better grasp the underlying concepts of both HAL and HATEOAS. It's a very simple service which allows users to see and post comments. Try posting a comment! You will need to create an account through the explorer first, so take a look at the *docs* links of the appropriate relations to learn how to interact with them.
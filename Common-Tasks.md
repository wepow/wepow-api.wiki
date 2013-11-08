The following tasks are written from the perspective of a user driving the [HAL Browser Client](https://api.wepowapp.com/explorer/hal_browser.html) manually. When building a client, one must decide which features are implemented and how to best translate these steps programmatically. As such, this is not a comprehensive list; it is intended as a way to become familiar with the API.

# <a name="retrieving-candidate-applications"></a>Retrieving a candidate's applications

Documentation coming soon.

# <a name="resetting-application"></a>Resetting an application

Documentation coming soon.

# <a name="viewing-candidate-application"></a>Viewing a candidate's application

In order to see a candidate's application, you must first navigate to the appropriate application. There are several ways to go about this:

* If you know the ID of the application, look for the [wepow:application](/docs/wepow%3Aapplication) templated relation.
* If you know the ID of the candidate, look for the [wepow:candidate](/docs/wepow%3Acandidate) templated relation. From there, follow the [wepow:applications](/docs/wepow%3Aapplications) relation and find the desired [wepow:application](/docs/wepow%3Aapplication).
* If you know the ID of the interview, look for the [wepow:interviews](/docs/wepow%3Ainterviews) relation. Afterwards, find the corresponding interview. From there, follow the [wepow:applications](/docs/wepow%3Aapplications) relation and find the desired [wepow:application](/docs/wepow%3Aapplication).

Once you are at the desired [wepow:application](/docs/wepow%3Aapplication), simply follow the relation [wepow:application:response](/docs/wepow%3Aapplication%3Aresponse), which can be opened as an iframe or as a stand-alone page.

# <a name="sending-application"></a>Sending an application

To send an application to a candidate, you must first navigate to the desired [wepow:interview](/docs/wepow%3Ainterview). From there, the [wepow:applications](/docs/wepow%3Aapplications) relation will be available. To create (and send) a new one, POST to it with the following information:

```
candidate : { email : 'candidate@email.com', first_name : 'John', last_name : 'Doe' }
```

This will create a [wepow:application](/docs/wepow%3Aapplication) for the [wepow:candidate](/docs/wepow%3Acandidate) that is associated with the given email. If the [wepow:candidate](/docs/wepow%3Acandidate) does not already exist, it will be created with the provided name information.

While the name information is optional, we strongly encourage sending it, as it makes searching for candidates easier and more convenient.

# <a name="receiving-notifications"></a>Receiving notifications

Documentation coming soon.

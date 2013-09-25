# wepow:applications:status

The representation of several applications' statuses. Use this resource to modify the [wepow:application:status](/docs/wepow%3Aapplication%3Astatus) of several applications at the same time.

## Actions

### PUT

#### Request

To change the statuses, send the following:

```
status : 'new'
```

Currently the only transition possible is to `new` status when the application can be reset, which is signaled by the presence of a [wepow:application:status](/docs/wepow%3Aapplication%3Astatus) resource in the desired [wepow:application](/docs/wepow%3Aapplication) resource.

The ids of the applications are provided through a URI Template, in the following fashion:

```
Template:
"wepow:applications:status": {
  "templated": true,
  "href": "/hypermedia/applications/{ids}/reset"
}

Example Substitution:
/hypermedia/applications/1,2,3/reset
```

The above URL would reference the applications with ids 1, 2 and 3.

#### Responses

* 204: The status updates have been attempted.
* 422: The requested status transition is invalid.

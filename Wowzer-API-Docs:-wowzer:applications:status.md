.

# wowzer:applications:status

The representation of several application's statuses. Use this resource to modify the [wowzer:application:status](#) of several applications at the same time.

## Actions

### PUT

#### Request

To change the statuses, send the following:

```
status : 'new'
```

Currently the only transition possible is to `new` status when the application can be reset, which is signaled by the presence of a [wowzer:application:status](#) resource in the desired [wowzer:application](#) resource.

The ids of the applications are provided through a URI Template, in the following fashion:

```
Template:
"wowzer:applications:status": {
  "templated": true,
  "href": "/hypermedia/applications/{ids}/reset"
}

Substitution (for ids : [1,2,3]):
/hypermedia/applications/1,2,3/reset
```

#### Responses

* 204: The status updates have been attempted.
* 422: The requested status transition is invalid.
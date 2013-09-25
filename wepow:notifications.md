# wepow:notifications

Collection resource consisting of all the [wepow:notification](/docs/wepow%3Anotification) resources for the current API key.

## Properties

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>count</td>
      <td>Number</td>
      <td>The total number of <a href='/docs/wepow%3Anotification'>wepow:notification</a> resources.</td>
    </tr>
  </tbody>
</table>

## Links / Embedded Resources

<table>
  <thead>
    <tr>
      <th>Relation</th>
      <th>Description</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>self</td>
      <td>The resource full representation</td>
    </tr>

    <tr>
      <td><a href='/docs/wepow%3Anotification'>wepow:notification</a></td>
      <td>Individual notifications for the API key</td>
    </tr>
  </tbody>
</table>

## Example

```
{
  "count" : 1,

  "_embedded" : {
    "wepow:notification": [
      {
        "id": "50cbad05a8326c0358000007",
        "callback_url": "http://sample.url/endpoint",
        "target": "application_status",
        "active": true,

        "_links": {
          "self": {
            "href": "/hypermedia/notifications/50cbad05a8326c0358000007"
          }
        }
      }
    ]
  },
  
  "_links" : {
    "self" : { "href" : "/notifications" }
  }
}
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.

### POST

#### Request

The desired values for the new [wepow:notification](/docs/wepow%3Anotification) properties.

Sample request:

```
{ "callback_url" : "https://sample.com/endpoint", "target": "application_status", ... }
```

#### Responses

* 204: The resource has been updated.
* 422: The input was invalid.

# wepow:notification

Use a notification resource to receive updates on specific events.

The currently supported notifications are:

* `application_status`: Sends the full [wepow:application](/docs/wepow%3Aapplication) representation whenever the `status` of any application changes.
* `application_evaluation_status`: Sends the full [wepow:application](/docs/wepow%3Aapplication) representation whenever the `evaluation_status` of any application changes.

The notification will be considered as received as long as a status code of 2xx is returned from the callback url. In the event of a status code of 4xx or 5xx, Wepow will attempt to send the notification again at progressively longer intervals, giving up after a few days. Make sure to validate the `date_updated` property of the notification object, and ignore anything which is older than the last accepted notification.  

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
      <td>id</td>
      <td>String</td>
      <td>The identifier of the resource</td>
    </tr>

    <tr>
      <td>target</td>
      <td>String</td>
      <td>Required -- The target of the callback — supported values: [application_status, application_evaluation_status]</td>
    </tr>

    <tr>
      <td>callback_url</td>
      <td>String</td>
      <td>Required -- The URL that the notification will be POSTed to</td>
    </tr>

    <tr>
      <td>username</td>
      <td>String</td>
      <td>The username of the callback url, for basic auth</td>
    </tr>

    <tr>
      <td>password</td>
      <td>String</td>
      <td>The password of the callback url, for basic auth</td>
    </tr>

    <tr>
      <td>active</td>
      <td>Boolean</td>
      <td>Whether the callback is active or not</td>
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
  </tbody>
</table>

## Example

```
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
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.

### PUT

#### Request

The desired updated values for the resource properties.

#### Responses

* 204: The resource has been updated.
* 422: The input was invalid.

### DELETE

#### Responses

* 204: The resource has been deleted.
* 422: The resource deletion failed.

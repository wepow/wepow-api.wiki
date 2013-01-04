.

# wowzer:applications

Collection resource consisting of [wowzer:application](#) resources.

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
      <td>The total number of <a href='#'>wowzer:application</a> resources.</td>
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
      <td><a href='#'>wowzer:application</a></td>
      <td>An array of application representations</td>
    </tr>
  </tbody>
</table>

## Example

```
{
  "count" : 1,

  "_embedded" : {
    "wowzer:application": [
      {
        "id": "4fbe6fe6a8326c0de7000003",
        "evaluation_status": "pending",
        "status": "new",

        "_links": {
          "self": {
            "href": "/hypermedia/applications/4fbe6fe6a8326c0de7000003"
          },
          "wowzer:interview": {
            "href": "/hypermedia/interviews/4fbe6d9ca8326c0c25000049"
          },
          "wowzer:candidate": {
            "href": "/hypermedia/candidates/4fbe6fe6a8326c0de7000001"
          }
        }
      }
    ]
  },
  
  "_links" : {
    "self" : { "href" : "/applications" }
  }
}
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.

### POST

#### Request

The desired values for the new [wowzer:application](#) properties.

#### Responses

* 204: The resource has been updated.
* 422: The input was invalid.
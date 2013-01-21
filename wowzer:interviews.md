# wowzer:interviews

Collection resource consisting of [wowzer:interview](/docs/wowzer%3Ainterview) resources.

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
      <td>The total number of <a href='/docs/wowzer%3Ainterview'>wowzer:interview</a> resources.</td>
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
      <td><a href='/docs/wowzer%3Ainterview'>wowzer:interview</a></td>
      <td>An array of interview representations</td>
    </tr>

    <tr>
      <td><a href='/docs/wowzer%3Ainterview'>wowzer:interview</a></td>
      <td>Templated -- A link to a specific interview</td>
    </tr>
  </tbody>
</table>

## Example

```
{
  "count" : 1,

  "_embedded" : {
    "wowzer:interview": [
    {
        "id": "4fbe6d9ca8326c0c25000049",
        "title": "IPX Tech Lead",
        "date_sent": "2012-05-24T17:29:13+00:00",
        "status": "active",
        "description": "Tech lead for the UJL team",
        "open_for_new_applications": true,
        "_links": {
          "self": {
            "href": "/hypermedia/interviews/4fbe6d9ca8326c0c25000049"
          },
          "wowzer:applications": {
            "href": "/hypermedia/interviews/4fbe6d9ca8326c0c25000049/applications"
          },
          "wowzer:applications:bulk": {
            "href": "/hypermedia/interviews/4fbe6d9ca8326c0c25000049/applications/bulk_create"
          }
        }
      }
    ]
  },
  
  "_links": {
    "self": {
      "href": "/hypermedia/interviews"
    },
    "wowzer:interview": {
      "templated": true,
      "href": "/hypermedia/interviews{/id}"
    }
  }
}
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.
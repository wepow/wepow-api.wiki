# wepow:interviews

Collection resource consisting of [wepow:interview](/docs/wepow%3Ainterview) resources.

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
      <td>The total number of <a href='/docs/wepow%3Ainterview'>wepow:interview</a> resources.</td>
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
      <td><a href='/docs/wepow%3Ainterview'>wepow:interview</a></td>
      <td>An array of interview representations</td>
    </tr>
    <tr>
      <td><a href='/docs/wepow%3Ainterview'>wepow:interview</a></td>
      <td>Templated -- A link to a specific interview</td>
    </tr>
    <tr>
      <td><a href='/docs/wepow%3Ainterviews%3Afrom-template'>wepow:interviews:from-template</a></td>
      <td>Create a new interview from an existing interview template</td>
    </tr>
  </tbody>
</table>

## Example

```
{
  "count" : 1,

  "_embedded" : {
    "wepow:interview": [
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
          "wepow:applications": {
            "href": "/hypermedia/interviews/4fbe6d9ca8326c0c25000049/applications"
          },
          "wepow:applications:bulk": {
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
    "wepow:interview": {
      "templated": true,
      "href": "/hypermedia/interviews{/id}"
    },
    "wepow:interviews:from-template": {
      "href": "/hypermedia/interviews/from_template"
    }
  }
}
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.
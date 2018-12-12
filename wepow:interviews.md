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
    }
  }
}
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.

### POST from_template

#### Parameters
<table>
  <thead>
    <tr>
      <th> Name </th>
      <th> Type </th>
      <th> Description </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td> interview_template_id </td>
      <td> String </td>
      <td> ID of the Wepow interview template which should be used to create the Wepow interview. </td>
    </tr>
    <tr>
      <td> title </td>
      <td> String </td>
      <td> Title for the new interview. </td>
    </td>
    <tr>
      <td> external_id </td>
      <td> String </td>
      <td> ID used in the external platform to identify this position/requisition. </td>
    </tr>
  </tbody>
</table>

#### Responses

* 201: The new interview representation is returned.
* 403: The account doesn't allow for more interviews to be created.
* 422: The input was invalid.
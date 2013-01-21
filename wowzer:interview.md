# wowzer:interview

An interview resource internally holds all the information required to conduct an interview with a candidate (i.e. an application). Externally, it provides a way to reach all the existing applications, create new ones, and general information about the interview.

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
      <td>title</td>
      <td>String</td>
      <td>The interview's title, which serves as the user's primary identifier</td>
    </tr>

    <tr>
      <td>date_sent</td>
      <td>DateTime</td>
      <td>The date and time of the first sent application for this interview</td>
    </tr>

    <tr>
      <td>status</td>
      <td>String</td>
      <td>The status of the interview — supported values: [pending, draft, closed, ready, active]</td>
    </tr>

    <tr>
      <td>description</td>
      <td>String</td>
      <td>The description of the interview, for clarification purposes</td>
    </tr>

    <tr>
      <td>open_for_new_applications</td>
      <td>Boolean</td>
      <td>Whether the interview supports new applications being created</td>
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
      <td><a href='/docs/wowzer%3Aapplications'>wowzer:applications</a></td>
      <td>The applications that are linked to this interview</td>
    </tr>

    <tr>
      <td><a href='/docs/wowzer%3Aapplications%3Abulk'>wowzer:applications:bulk</a></td>
      <td>The relation where several applications can be created in a single request</td>
    </tr>
  </tbody>
</table>

## Example

```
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
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.
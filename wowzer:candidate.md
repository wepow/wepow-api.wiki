# wowzer:candidate

A candidate resource has the basic personal information of the candidate, along with all the applications that he/she has been invited to answer.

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
      <td>first_name</td>
      <td>String</td>
      <td>The candidate's first name</td>
    </tr>

    <tr>
      <td>last_name</td>
      <td>String</td>
      <td>The candidate's last name</td>
    </tr>

    <tr>
      <td>name</td>
      <td>String</td>
      <td>The candidate's full name</td>
    </tr>

    <tr>
      <td>email</td>
      <td>String</td>
      <td>The candidate's email where the applications are sent</td>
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
      <td>The applications that are linked to this candidate</td>
    </tr>
  </tbody>
</table>

## Example

```
{
  "id": "4fbe6fe6a8326c0de7000001",
  "first_name": "Test",
  "last_name": "Dude",
  "email": "test@test.com",

  "_embedded": {
    "wowzer:application": [
      {
        "id": "4fbe6fe6a8326c0de7000003",
        "date_sent": "2012-05-24T17:29:13+00:00",
        "date_completed": "2012-05-24T17:53:17+00:00",
        "evaluation_status": "pending",
        "status": "completed",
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
  }

  "_links": {
    "self": {
      "href": "/hypermedia/candidates/4fbe6fe6a8326c0de7000001"
    }
  }
}
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.
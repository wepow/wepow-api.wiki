# wepow:application

An application resource is an individual response to an interview from a specific candidate. It's purpose is to track where in the application process the candidate is in.

The statuses have the following meanings:

* new : The application has been created
* sent : The application invitation has been sent to the candidate's email
* delivered : The email has arrived to the candidate's email server
* opened : The candidate has opened the invitation email
* started : The candidate has opened the application link
* in_progress : The candidate has begun answering the application
* completed : The candidate has finished the application
* expired : The interview or the application has expired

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
      <td>date_sent</td>
      <td>DateTime</td>
      <td>The date and time when the application was sent by the recruiter</td>
    </tr>

    <tr>
      <td>date_completed</td>
      <td>DateTime</td>
      <td>The date and time when the application was completed by the candidate</td>
    </tr>

    <tr>
      <td>date_updated</td>
      <td>DateTime</td>
      <td>The date and time of the last moment the state of this resource changed</td>
    </tr>

    <tr>
      <td>status</td>
      <td>String</td>
      <td>The status of the application — supported values: [new, sent, delivered, opened, started, in_progress, completed, expired]</td>
    </tr>

    <tr>
      <td>evaluation_status</td>
      <td>String</td>
      <td>The status of the application's evaluation — supported values: [approved, pending, dismissed]</td>
    </tr>

    <tr>
      <td>external_id</td>
      <td>String</td>
      <td>Use this field to track new applications and link them to a different system. This field can only be set upon creation, and cannot be edited</td>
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
      <td>The interview that this application belongs to</td>
    </tr>

    <tr>
      <td><a href='/docs/wepow%3Acandidate'>wepow:candidate</a></td>
      <td>The candidate that this application belongs to</td>
    </tr>

    <tr>
      <td><a href='/docs/wepow%3Aapplication%3Aresponse'>wepow:application:response</a></td>
      <td>The link to the candidate's response in the WePow web app</td>
    </tr>

    <tr>
      <td><a href='/docs/wepow%3Aapplication%3Astatus'>wepow:application:status</a></td>
      <td>The status representation of the application - only available if the status can be modified</td>
    </tr>

    <tr>
      <td><a href='/docs/wepow%3Aapplication%3Ainvitation'>wepow:application:invitation</a></td>
      <td>The candidate's invitation representation for the application</td>
    </tr>

    <tr>
      <td><a href='/docs/wepow%3Aapplication%3Ainvitation'>wepow:application:invitation-link</a></td>
      <td>The candidate's invitation link representation for the application</td>
    </tr>
  </tbody>
</table>

## Example

```
{
  "id": "4fbe6fe6a8326c0de7000003",
  "date_sent": "2012-05-24T17:29:13+00:00",
  "evaluation_status": "pending",
  "status": "sent",

  "_links": {
    "self": {
      "href": "/hypermedia/applications/4fbe6fe6a8326c0de7000003"
    },
    "wepow:interview": {
      "href": "/hypermedia/interviews/4fbe6d9ca8326c0c25000049"
    },
    "wepow:candidate": {
      "href": "/hypermedia/candidates/4fbe6fe6a8326c0de7000001"
    }
  }
}
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.

### DELETE

#### Responses

* 204: The resource has been deleted.
* 422: The resource deletion failed.

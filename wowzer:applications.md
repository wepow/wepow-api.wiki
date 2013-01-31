# wowzer:applications

Collection resource consisting of [wowzer:application](/docs/wowzer:application) resources.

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
      <td>The total number of <a href='/docs/wowzer%3Aapplication'>wowzer:application</a> resources.</td>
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
      <td>The interview that these applications belongs to</td>
    </tr>

    <tr>
      <td><a href='/docs/wowzer%3Aapplication'>wowzer:application</a></td>
      <td>An array of application representations</td>
    </tr>

    <tr>
      <td><a href='/docs/wowzer%3Aapplication'>wowzer:application</a></td>
      <td>Templated -- A link to a specific application</td>
    </tr>

    <tr>
      <td><a href='/docs/wowzer%3Aapplications%3Astatus'>wowzer:applications:status</a></td>
      <td>Templated -- The status resource of several applications</td>
    </tr>

    <tr>
      <td><a href='/docs/wowzer%3Aapplications%3Ainvitation'>wowzer:applications:invitation</a></td>
      <td>Templated -- The candidate invitation resource of several applications</td>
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
    "self": {
      "href": "/hypermedia/interviews/4fbe6d9ca8326c0c25000049/applications"
    },
    "wowzer:application": {
      "templated": true,
      "href": "/hypermedia/applications{/id}"
    },
    "wowzer:applications:status": {
      "templated": true,
      "href": "/hypermedia/applications/{ids}/reset"
    },
    "wowzer:applications:invitation": {
      "templated": true,
      "href": "/hypermedia/applications/{ids}/resend"
    }
  }
}
```

## Actions

### GET

#### Responses

* 200: The resource representation is returned.

### POST

#### Request

A new [wowzer:application](/docs/wowzer%3Aapplication) can be created by sending the following params:

* candidate : The candidate object that will be associated to the new application.
* **candidate[email]** : The email of the candidate.
* candidate[first_name] : The first name of the candidate (or equivalent).
* candidate[last_name] : The last name of the candidate (or equivalent).

Only the email is required, although it is strongly recommended to include everything, as this will aid in searching and improve the recruiter's experience. If the candidate already exists, the new application will be sent to him / her. Otherwise, a new candidate will be created and the new application will be sent to him / her.

Sample request:

```
{ "candidate" : { "email" : "candidate@email.com", "first_name" : "John", "last_name" : "Doe" } }
```

#### Responses

* 200: The new resource representation is returned.
* 422: The input was invalid or the interview is not accepting new applications.
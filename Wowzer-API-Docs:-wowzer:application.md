.

# wowzer:application

An application resource is an individual response to an interview from a specific candidate. It's purpose is to track where in the application process the candidate is in.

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
      <td>evaluation_status</td>
      <td>String</td>
      <td>The status of the application's evaluation — supported values: [approved, pending, dismissed]</td>
    </tr>

    <tr>
      <td>status</td>
      <td>String</td>
      <td>The status of the application — supported values: [new, sent, in_progress, completed, expired]</td>
    </tr>

  </tbody>
</table>

## Links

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
```

## Actions
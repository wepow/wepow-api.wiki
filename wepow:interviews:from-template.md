# wepow:interviews:from-template

Create a new interview based from an existing interview template.

## Actions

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
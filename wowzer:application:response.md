# wowzer:application:response

This resource is a link to the web application where the answer of a candidate can be seen. Any of the following links might be present:

## Standard

This link has the key `"name" : "standard"`, and leads to the candidate's response in the Wowzer's web application. If the users are not logged into Wowzer, they will be prompted to do so before being redirected.

## Iframe

This link has the key `"name" : "iframe"`, and leads to a read-only view of the candidate's response in the Wowzer's web application, which doesn't require authentication. If the users are logged in, or log in once reaching this view, they will have access to their usual write permissions.

This link is valid for a limited time, so it should not be stored for later use. Every time this resource is present, the link's tokens will be regenerated to ensure freshness. At the same time, any specific link will only work a limited amount of times before logging in becomes necessary.
I wanted to sum up how oauth works, but the article we read (https://developer.okta.com/blog/2018/08/21/build-secure-rest-api-with-node) had a great summation that I don't need to improve upon.  This OAuth cycle looks like this:

Server B sends a secret key to the authorization server to prove who they are and asks for a temporary token.
Server B then consumes the REST API as usual but sends the token along with the request.
Server A asks the authorization server for some metadata that can be used to verify tokens.
Server A verifies the Server B’s request.
If it’s valid, a successful response is sent and Server B is happy.
If the token is invalid, an error message is sent instead, and no sensitive information is leaked.

looks simple enough but when it works it's like magic!  Secure authorization handled by a third party has many benefits for an application.
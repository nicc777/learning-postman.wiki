# First steps: Prepare for the testing of the services

One of the variables required for testing the user profile service is the returned value of the `sub` parameter in the access token.

Referring back to the [authentication section](2_Authentication), run the `curl` command to get an access token. An example run may look something like the following, with the sensitive information redacted:

```bash
$ curl --request POST \
  --url https://dev-y0ottw4e.auth0.com/oauth/token \
  --header 'content-type: application/json' \
  --data '{"client_id":"xxxxxxxxxx","client_secret":"xxxxxxxxxxxxxxxxxxxx","audience":"http://localhost:5000","grant_type":"client_credentials"}'

{"access_token":"xxxxxxxxxxxxxxxxxxxx.xxxxxxxxxxxxxxxxxxxx.xxxxxxxxxxxxxxxxxxxx","expires_in":86400,"token_type":"Bearer"}      
```

A service like [jwt.io](https://jwt.io/) can be used to decode the JWT:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_22.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_22.png" alt="Trail Map" width="400" height="236"></a>
</center>

Copy the value of the `sub` parameter.

Create a CSV file on your system named `postman_learning_auth0_creds.csv` with the following content:

```csv
auth0_client_id,auth0_client_secret,expected_sub
xxxxxxxxxxxxxxxxxxxx,xxxxxxxxxxxxxxxxxxxx,xxxxxxxxxxxxxxxxxxxx@clients
```

| Field Name          | Field Value                                                                                           |
|---------------------|-------------------------------------------------------------------------------------------------------|
| auth0_client_id     | The Auth0 Application Client ID                                                                       |
| auth0_client_secret | The Auth0 generated secret                                                                            |
| expected_sub        | The expected value for the `sub` parameter - the `auth0_client_secret` value with `@clients` appended |

# Request: Return the status of the service

This request does not require any authorization, but some tests will be added to test the basic functionality of the request.

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_20.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_20.png" alt="Trail Map" width="400" height="113"></a>
</center>

Ensure the `Collections` (1) tab is selected. Select the `Return the status of the service` (2) request and ensure also that the `Tests` (3) tab is selected.

On the right hand side are some handy code snippet shortcuts (4).

Make sure the curser is in the `Tests` edit window. Add the following tests:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response time is less than 200ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(200);
});

pm.test("Test return timestamp", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.timestamp).to.gt(1000);
});
```

The first two tests above is as is from the example snippets (4). The third was was also from the snippets, but slightly modified (compere to the snippet titled `Response body JSON value check`).

# Request: Get the user profile

This request requires an authorization token. The token will be passed by parameter which will be set by the [collection pre-requisite script](4_Postman_Collection_Setup).

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_21.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_21.png" alt="Trail Map" width="400" height="113"></a>
</center>

On the `Authorization` tab, in the `Token` edit box add the variable `{{access_token}}`.

Next, on the `Tests` tab enter the following tests:

```javascript
pm.test("Status test", function () {
    pm.response.to.have.status(200);
});

pm.test("Response time is less than 200ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(200);
});

pm.test("Machine Client Id test", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.machineClientId).to.eql(pm.iterationData.get('expected_sub'));
});

pm.test("JWT gty value test", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.authorizationType).to.eql('client-credentials');
});
```

**_Note_**: The `Machine Client Id test` value is tested against the value in the CSV file column `expected_sub`.

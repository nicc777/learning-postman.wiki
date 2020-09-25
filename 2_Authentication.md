# Setting up Auth0 for a demo service

The scenario involves a machine-to-machine type integration which will allow for the use of the [Client Credentials Flow](https://auth0.com/docs/flows/client-credentials-flow) to be used.

Consult the Auth0 documentation in order to [select the appropriate flow](https://auth0.com/docs/authorization/which-oauth-2-0-flow-should-i-use) for your use-case.

The following steps will demonstrate setting up an API definition, followed by setting up a machine-to-machine application that is linked to the API.

## Step 1 - Setup an API

Log on to Auth0 and navigate to `APIs` from where the `Create API` button can be clicked:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_01.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_01.png" alt="Trail Map" width="400" height="82"></a>
</center>

Complete the form with the following values:

| Field             | Value                 |
|-------------------|-----------------------|
| Name              | Postman Lab API       |
| Identifier        | http://localhost:5000 |
| Signing Algorithm | RS256                 |

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_02.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_02.png" alt="Trail Map" width="400" height="360"></a>
</center>

The API is now defined and for now no additional configuration is required.

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_03.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_03.png" alt="Trail Map" width="400" height="88"></a>
</center>

## Step 2 - Create a new Application

Navigate to `Applications` from where the `Create Application` button can be clicked:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_04.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_04.png" alt="Trail Map" width="400" height="83"></a>
</center>

On the next screen enter the name of the application and select the `machine-to-machine Applications` option

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_05.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_05.png" alt="Trail Map" width="400" height="334"></a>
</center>

On the next screen select the API created in the previous step

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_06.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_06.png" alt="Trail Map" width="400" height="246"></a>
</center>

ANd the application is now defined and ready to test

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_07.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/auth0_07.png" alt="Trail Map" width="400" height="296"></a>
</center>

On the final page some example `curl` commands (as well as other language examples) is shown.

A quick test can be performed to verify everything is working correctly:

```bash
$ curl --request POST \
  --url https://dev-xxxxx.auth0.com/oauth/token \
  --header 'content-type: application/json' \
  --data '{"client_id":"xxxxxxxxxx","client_secret":"xxxxxxxxxxxxxxxxxxxx","audience":"http://localhost:5000","grant_type":"client_credentials"}'
{"access_token":"xxxxxxxxxx.xxxxxxxxxx.xxxxxxxxxx","expires_in":86400,"token_type":"Bearer"}%   
```

**_Note_**: Some sensitive information above have been redacted using `x` characters. 

**_Important_**: Take note of the `--data` parameter as this content will later be used in Postman.

A successful response will include an `access_token`.

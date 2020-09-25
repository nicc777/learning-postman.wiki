# Collection Pre-requisite Scripts

First, open the Collections editor by clicking on the three dots and then select `Edit`:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_09.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_09.png" alt="Trail Map" width="400" height="638"></a>
</center>

Select the `Variables` TAB.

The [Collection Variable](https://learning.postman.com/docs/sending-requests/variables/) `baseUrl` have already been populated from the OpenAPI 3 definition (`servers` section).

No additional variables have to be added, but some will be added programmatically.

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_10.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_10.png" alt="Trail Map" width="400" height="437"></a>
</center>

Select the `Authorization` TAB and ensure that `Bearer Token` has been selected as the type (this too should have been automatically detected from the OpenAPI 3 import)

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_11.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_11.png" alt="Trail Map" width="400" height="437"></a>
</center>

Next, select the `Pre-requisite Scripts` TAB and past the following code:

```javascript
const service_url = pm.environment.get('service_protocol') + '://' + pm.environment.get('service_host') + ':' + pm.environment.get('service_port');

pm.collectionVariables.set('baseUrl', service_url);
console.log('Set baseUrl to ', pm.collectionVariables.get('baseUrl'));

pm.collectionVariables.set('TEST_VAR', '123abc');

/*
  The next section will re-acquire an access token if the previous one doesn't exist or has expired.

  The equivalent "curl" command is:

  $ curl --request POST \
  --url {{auth0_login_url}} \
  --header 'content-type: application/json' \
  --data '{"client_id":{{auth0_client_id}},"client_secret":{{auth0_client_secret}},"audience": {{base_url}},"grant_type":"client_credentials"}'
*/

const auth_api_url = pm.globals.get("auth0_login_url");
const auth0_client_id = pm.iterationData.get("auth0_client_id");
const auth0_client_secret = pm.iterationData.get("auth0_client_secret");
const base_url = pm.collectionVariables.get("baseUrl");
console.log('AUth0 URL: ', auth_api_url);
console.log('base_url=', base_url);

const auth0_data = {
    "client_id": auth0_client_id,
    "client_secret": auth0_client_secret,
    "audience": base_url,
    "grant_type": "client_credentials"
};

console.log({auth0_data});

const echoPostRequest = {
  url: auth_api_url,
  method: 'POST',
  header: 'Content-Type: application/json',
  body: {
    mode: 'application/json',
    raw: JSON.stringify(auth0_data)
  }
};

var getToken = true;

if (!pm.collectionVariables.get('accessTokenExpiry') || 
    !pm.collectionVariables.get('access_token')) {
    console.log('Token or expiry date are missing')
} else if (pm.collectionVariables.get('accessTokenExpiry') <= (new Date()).getTime()) {
    console.log('Token is expired')
} else {
    getToken = false;
    console.log('Token and expiry date are all good');
}

if (getToken === true) {
    pm.sendRequest(echoPostRequest, function (err, res) {
    console.log(err ? err : res.json());
        if (err === null) {
            console.log('Saving the token and expiry date')
            var responseJson = res.json();
            console.log('AUTH0 RESPONSE DATA');
            console.log({responseJson});
            pm.collectionVariables.set("access_token", responseJson.access_token);
    
            var expiryDate = new Date();
            expiryDate.setSeconds(expiryDate.getSeconds() + 600);
            pm.collectionVariables.set("accessTokenExpiry", expiryDate.getTime());

            console.log('Set new token value...');
            console.log('access_token=', pm.collectionVariables.get("access_token"));
            console.log('accessTokenExpiry=', pm.collectionVariables.get("accessTokenExpiry"));
        }
    });
}
```

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_12.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_12.png" alt="Trail Map" width="400" height="437"></a>
</center>

Click the `Update` button once done.

## Script Discussion

The primary function of this script is to handle authentication (if required). A call will be made to the Auth0 end-point with the appropriate credentials after which the access token is received.

The access token is cached in a collection variable together with a timestamp when it was last updated. This script will refresh the token every 10 minutes (600 seconds).

The credentials will be extracted from a CSV file when the collection is run.

Refer to the [Postman JavaScript reference](https://learning.postman.com/docs/writing-scripts/script-references/postman-sandbox-api-reference/) for more information on how to reference variables and in particular variables in data files.

The CSV file format is handy in that each header field (in row 1) will be translated into the variable name when using something like `pm.iterationData.get("variable_name");`.

When the collection is run, it will run the same amount of times as the number of rows in the CSV file.

For this example, the CSV file is only used to store the API credentials, but variables to be used in the actual API calls can also be stored here.

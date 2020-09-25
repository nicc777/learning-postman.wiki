# Creating a new environment

Once the [collection](4_Postman_Collection_Setup) have been configured, an environment can be created. Environments are useful for testing API's as they are rolled out to different development and/or testing environments which many organizations use to test their applications before deploying to production.

To create a new environment, click the environment "eye" icon and click the `Add` link:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_13.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_13.png" alt="Trail Map" width="400" height="437"></a>
</center>

Define the following variables:

| Field             | Value                         |
|-------------------|-------------------------------|
| service_host      | localhost                     |
| service_port      | 5000                          |
| service_protocol  | http                          |

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_14.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_14.png" alt="Trail Map" width="400" height="437"></a>
</center>

Click the `Add` button once done.

Make sure you now select the `DEV` environment:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_15.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_15.png" alt="Trail Map" width="400" height="437"></a>
</center>

Inspecting the environment variables, should now yield something like this:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_16.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_16.png" alt="Trail Map" width="400" height="437"></a>
</center>

# Adding a Global Variable

Click the `Edit` link to add a new global variable:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_17.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_17.png" alt="Trail Map" width="400" height="437"></a>
</center>

Define the following variable:

| Field             | Value                         |
|-------------------|-------------------------------|
| auth0_login_url   | xxxxxxxxx                     |

**_Note_**: The value you will obtain from your Auth0 account's `Postman Lab` Application page, on the `Quick Start` tab.

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_18.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_18.png" alt="Trail Map" width="400" height="437"></a>
</center>

Remember to click the `Save` button once done.

You should now have the following environment view:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_19.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_19.png" alt="Trail Map" width="400" height="437"></a>
</center>


# Running a collection

Finally everything has been set-up and ready for testing.

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_23.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_23.png" alt="Trail Map" width="400" height="250"></a>
</center>

Clicking the arrow to expand the menu (screenshot above) will expand the menu and reveal the `Run` option:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_24.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_24.png" alt="Trail Map" width="400" height="221"></a>
</center>

On the next sreen, select the CSV file (1) that was created in the [Postman Request Fine Tuning](6_Postman_Request_Fine_Tuning) section:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_25.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_25.png" alt="Trail Map" width="400" height="264"></a>
</center>

Finally click `Run Lab Test` (2) and expect something like the following:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_26.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_26.png" alt="Trail Map" width="400" height="264"></a>
</center>

From the tests, only one test has failed which was the test for the API returning in less than 200ms. Depending on your network and where you are testing from, not all users may experience this failure. This test was done from a network rather far from the Auth0 API end-point as can be seen, the total time was over 1900 milliseconds. The bulk of this time was waiting for a response from the Auth0 API.

Once the `access_token` (variable) is cached, subsequent tests can be run, for example by clicking the `Retry` button and these tests should run just fine since the token is now cached for 10 minutes. In these cases, the screen will look something like the following:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_27.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_27.png" alt="Trail Map" width="400" height="264"></a>
</center>

It is also possible to view the console output to see the values of all our `console.log()` commands in the script, by expanding the console:

<center>
    <p>click on the image for a larger version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_28.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_28.png" alt="Trail Map" width="400" height="264"></a>
</center>

# Conclusion

In this demo the ability to use Postman to test an API was examined. The demonstration relied on scripting to obtain the necessary access token and various variables were used in various areas of the overall set-up to ensure the relevant data is always used based on the environment.



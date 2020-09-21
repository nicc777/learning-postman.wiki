# First Steps

All examples assume a locally installed version of Postman. The examples here are based on version `7.32.0` of the Linux application.

Before anything can be done, a new workspace needs to be created:

<center>
    <p>click on the map for a image version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_01.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_01.png" alt="Trail Map" width="400" height="85"></a>
</center>

Click on the Workspace down arrow and click the `Create New` link.

Complete the following details:

| Field             | Value                         |
|-------------------|-------------------------------|
| Name              | Postman Lab                   |
| Summary           | `Anything that suites you...` |
| Type              | Team                          |


Team functionality is optional - it is not yet covered in this Wiki

<center>
    <p>click on the map for a image version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_02.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_02.png" alt="Trail Map" width="400" height="442"></a>
</center>

# Defining an API

Start by defining an API. Ensure the API tab is selected:

<center>
    <p>click on the map for a image version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_03.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_03.png" alt="Trail Map" width="400" height="442"></a>
</center>

Complete the following details:

| Field             | Value                         |
|-------------------|-------------------------------|
| Name              | Lab API                       |
| Version           | 1.0.0                         |
| Schema Type       | OpenAPI 3.0                   |
| Schema Format     | YAML                          |

The select the file at `$PROJECT_HOME/api-definition/demo-service.yaml`

<center>
    <p>click on the map for a image version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_04.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_04.png" alt="Trail Map" width="400" height="442"></a>
</center>

Clicking on the `Define` TAB should now show your imported YAML file

<center>
    <p>click on the map for a image version</p>
    <a href="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_05.png"><img src="https://raw.githubusercontent.com/nicc777/learning-postman/master/images/postman_05.png" alt="Trail Map" width="400" height="153"></a>
</center>

# Creating a Collection

todo
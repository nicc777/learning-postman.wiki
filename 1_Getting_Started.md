# Conventions

The examples provided will include commands to be run in a terminal and since there are some differences between operating systems and shells, it is important to take note of the following conventions:

**The command prompt**

The ` $ ` character indicates the normal shell prompt of a normal user. Following this prompt you will find the command to be run with any parameters, for example:

```bash
$ ls -lah
```

Sometimes the output of the command may also be shown. The following example shows two different commands being executed with their output:

```bash
$ /bin/ls -lah
total 72K
drwxrwxr-x 7 nicc777 nicc777 4.0K Sep 21 04:11 .
drwxrwxr-x 5 nicc777 nicc777 4.0K Sep 21 04:17 ..
drwxrwxr-x 2 nicc777 nicc777 4.0K Sep 19 11:41 api-definition
-rw-rw-r-- 1 nicc777 nicc777  30K Sep 21 04:09 basic_design.drawio
drwxrwxr-x 8 nicc777 nicc777 4.0K Sep 21 04:14 .git
-rw-rw-r-- 1 nicc777 nicc777 1.8K Sep 21 04:07 .gitignore
drwxrwxr-x 2 nicc777 nicc777 4.0K Sep 19 11:48 images
-rw-rw-r-- 1 nicc777 nicc777 1.1K Sep 21 04:07 LICENSE
-rw-rw-r-- 1 nicc777 nicc777 2.6K Sep 20 09:43 README.md
drwxrwxr-x 5 nicc777 nicc777 4.0K Sep 20 18:05 test-service
drwxrwxr-x 2 nicc777 nicc777 4.0K Sep 20 09:40 .vscode

$ head -2 README.md 

- [Postman Learnings via Demo App](#postman-learnings-via-demo-app)
```

**Shell Environment Variables**

The following environment variables will be used throughout the wiki:

| Environment Variable | Description                                                                        |
|----------------------|------------------------------------------------------------------------------------|
| $PROJECT_HOME        | The directory where the repo was cloned into, for example `~/git/learning-postman` |
| $HOME                | Your home directory (this variable may already be set by the shell)                |
| SPECIFICATION_DIR    | The location of the OpenAPI 3 configuration file                                   |

After cloning the repo, open a terminal and navigate into the project directory and set the `$PROJECT_HOME` variable:

```bash
$ cd git/learning-postman

$ pwd
/home/username/git/learning-postman

$ export PROJECT_HOME=/home/username/git/learning-postman

$ env | grep PROJECT_HOME
PROJECT_HOME=/home/username/git/learning-postman

$ export SPECIFICATION_DIR=$PROJECT_HOME/api-definition
```

**_Note_**: You may need to consult your operating system documentation in order to set your environment variables appropriately.

# Setting up your local environment

Assuming the repo was cloned and all system requirements as [per the project README](https://github.com/nicc777/learning-postman) are satisfied, the following additional preparation can be done:

* Prepare a Python Virtual Environment
* Activate the Python virtual environment and install dependencies
* Running the demo service

All commands, unless otherwise indicated, assume the current directory is `$PROJECT_HOME`.

**Prepare a Python Virtual Environment**

Run the following command:

```bash
$ python3 -m venv venv
```

**Activate the Python virtual environment and install dependencies**

```bash
$ . venv/bin/activate
$ pip3 install connexion[swagger-ui] python-jose
```

A lot of additional dependencies will also be installed

**Running the demo service**

The service include a simple command wrapper to easily start the development server. But first, the Python package need to be built and installed:

```bash
$ cd test-service

$ python3 setup.py sdist

$ pip3 install dist/test_service-1.0.0.tar.gz 
```

Now the service can be started:

```bash
$ export SWAGGER_UI=1
$ test-service
 * Serving Flask app "test_service.demo_service" (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
```

**_Note_**: the export of the `SWAGGER_UI` variable is to enable the UI which will be at http://localhost:5000/ui 

A quick test can be performed by running the following command in a separate terminal:

```bash
$ curl http://localhost:5000/readiness
{
  "timestamp": 1600657233
}
```


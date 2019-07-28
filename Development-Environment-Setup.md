## Getting the code
  * Clone the repository `$ git clone https://github.com/Velle-log/hs-api`
## Installation
  * Install **python-3.7** from [here](https://www.python.org/downloads/)
  * Install **rabbitmq-server**: `$ sudo apt install rabbitmq-server` and make sure it is running.
  * Install **pip3** if not already installed `$ sudo apt install python3-pip`
  * Install **Pipenv** for dependency management `$ pip3 install pipenv`
  * Install dependencies by going inside **hs-api** and `$ pipenv install`  
> **Note**: From now on I will use `$ pipenv run xyz abc` to run commands under the virtual environment. Alternatively you can just open a new shell with virtual-environment created by running `$ pipenv shell` and then running `$ xyz abc` and other commands.  

> It's a good practice to use `$ pipenv run xyz abc` to run commands for the same reason we use `sudo` in linux instead of just logging in as `root` and executing commands. On the other hand it gives you enough time to contemplate over how bad your life has gone that you have to work on this project.  

> **Note**: Furthermore, make sure that your `manage.py` is executable. Or change permissions by `$ chmod u+x manage.py`. Read more about `chmod` [here](https://linux.die.net/man/1/chmod)

## Database intialisation
  * Initialize the database file in local by running `$ pipenv run ./manage.py migrate`
  * Create a superuser `$ pipenv run ./manage.py createsuperuser`
  * Export environment variables as provided in this [wiki](https://github.com/Velle-log/hs-api/wiki/%5BTechnical%5D-%5BImplementation%5D-Authentication)  
  * Run **celery**: `$ pipenv run celery -A api worker --loglevel=info`
  * Run the server `$ pipenv run ./manage.py runserver`
  * Now open browser and go to `http://localhost:8000/admin/`
  * Login and create an **Application**
  * Change **Application's** `client_type` to **public** and leave other fields as they are.
  * Run the following commands to setup the log directory (Windows users should skip this step)
```
mkdir /var/log/hs-api
touch /var/log/hs-api/debug.log
chown -R <user>:<user> /var/log/hs-api
```
  * For Windows users:
```
Update setting variable `DEBUG_FILE_NAME` to a user-accessible file path.
```

### Now you are running the dev server. Refer to this [wiki](https://github.com/Velle-log/hs-api/wiki/Git-Workflow) for git workflow conventions to follow while contributing.
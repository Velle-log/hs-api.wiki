## Set Up
  * Copy env variable defaults to `.env.sh` with the updated build environment values. Default structure and variables are available in `.env.defaults.sh`.
`$ cp .env.default .env`

  * Install **docker** following these [instructions for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/#prerequisites). Windows & Mac users install [Docker Desktop](https://www.docker.com/products/docker-desktop).

  * Ubuntu users will have to [install docker-compose](https://docs.docker.com/compose/install/) tool separately.

  * If docker is not running then start the docker service by

**Linux:**

`service docker start`

**Windows:**

Just start the docker application.

  * If docker is not running then start the docker service by

`pipenv install`

**NOTE:** This step requires you to have `pipenv` installed along with `python3.7`. To install `pipenv` use `pip install pipenv`


## Using build commands

**Command:**

`pipenv run python manage.py build`

```
optional arguments:
  -h, --help            show this help message and exit
  -f [FILE], --file [FILE]
                        Path of Dockerfile
  -t [TAG], --tag [TAG]
                        Tag/Name of docker image
  --push                Push to docker repository after build.
  --prod                Build production image.
  --run                 Run image after build.
```

**`--file / -f`:** The path of docker file. If left unspecified, it uses `Dockerfile.dev` of current working directory if build environment is `dev` and `Dockerfile` of current working directory if build environment is `prod`.

**`--tag / -t`:** The Name/Tag for the built docker image. If left unspecified, it uses 'hs-api' as default.

**`--push`:** If specified then the image will be pushed to docker.io repository for the logged in user if image tag has no repository specified. It will push to the specified repository if tag specifies the repository. Execution of this step is dependent on preceding building and running steps (if specified).

**`--prod`:** If specified then image will be built using prod default specifications.

**`--run`:** If specified then the image will be executed on 8000 port on local system if built successfully. The container will be tagged using the provided tag appended with "_exec" string. Default: `hs-api_exec`.

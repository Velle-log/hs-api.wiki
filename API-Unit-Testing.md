## Writing Tests

 * Each app contains either a `tests.py` module or a `tests` directory containing a bunch of sub-modules.  
 * Each sub-module must be prefixed with `test_`/`tests_` (required by `django-nose`, can be overridden).   

## Running Tests

```
# run tests
>>> docker exec -it api pipenv run ./manage.py run_tests

# check coverage
>>> docker exec -it api pipenv run ./manage.py run_coverage
```

**Note**: Please refer to [this](https://www.django-rest-framework.org/api-guide/testing/) for more details on how to unit test Django REST APIs.
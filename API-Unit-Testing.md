## Writing Tests

 * Each app contains either a `tests.py` module or a `tests` directory containing a bunch of sub-modules.  
 * Each sub-module must be prefixed with `test_`/`tests_` (required by `django-nose`, can be overridden).   

## Running Tests

```
# run tests
>>> ./run_tests.sh

# check coverage
>>> ./run_test_coverage.sh
```

**Note**: Please refer to [this](https://www.django-rest-framework.org/api-guide/testing/) for more details on how to unit test Django REST APIs.
## Setup Periodic Tasks

* Start scheduler using `celery beat`  
```
docker exec -i api pipenv run \
    celery beat \
        -A api
        -l info -f "/var/log/hs-api/celerybeat.log" \
        -S django_celery_beat.schedulers:DatabaseScheduler
```

* List defined tasks
```
docker exec -i api pipenv run \
    ./manage.py run_tasks -l

# _Output_
# Tasks:
# 1. <Task 1>
# 2. <Task 2>
```

* Add defined tasks  
```
docker exec -i api pipenv run \
    ./manage.py run_tasks
```

The above command will create all defined tasks in the database.  

* Filter and/or disable tasks
```
docker exec -i api pipenv run \
    ./manage.py run_tasks \
        -t task1 task2 \
        -e task3 task5
```

The above command will enable only `task1` and `task2` and disable `task3` and `task5`.

* Defining new tasks  
    * Edit `commands.management.commands.run_tasks`.  
    * Add `<task_name>` string to `ALL_TASKS` list.  
    * Create a method `_<task_name>` in the class to create & return a new `PeriodicTask` instance.  
    * Run following command to update all tasks:  
```
docker exec -i api pipenv run \
    ./manage.py run_tasks
```

Or, specify option `-o/--override-tasks` with task names to update the specified tasks.

**Note**: Alternatively, you can setup tasks using Django setting `CELERY_BEAT_SCHEDULE` or [app.conf.beat_schedule](https://docs.celeryproject.org/en/latest/userguide/periodic-tasks.html#crontab-schedules).
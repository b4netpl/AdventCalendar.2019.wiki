## virtualenv setup

```
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
```

## flask setup with modules from requirements.txt

```
python -m pip install -r requirements.txt
```

## edit `.flaskenv`:

```
FLASK_APP=advencal
SECRET_KEY=whatever
```

## initialize db schema

```
flask db init
flask db migrate -m "initial migration"
flask db upgrade
```

## load initial data

### load empty calendar

This will load empty calendar data into db. **NOTE:** This will erase all quests/answers data from db! 
```
flask init-data empty-calendar
```

### load Help section contents
This will erase all contents of Help section and load default ones in language selected.
```
flask init-data help-load en
```

### create test user

This will create a new admin user with username `test` and prompt for password.
```
flask init-data create-user --username test
```

## create quests dir

```
mkdir advincal/static/quests
```

## run local instance

```
flask run
```
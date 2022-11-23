virtualenv setup
```
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
```
flask setup with latest version of modules
```
python -m pip install Flask python-dotenv
```
flask setup with modules from requirements.txt
```
python -m pip install -r requirements.txt
```
edit `.flaskenv`:
```
FLASK_APP=advencal
SECRET_KEY=whatever
```
initialize db schema
```
flask db init
flask db migrate -m "initial migration"
flask db upgrade
```
load initial data
```
flask init-db-data
```
create quests dir
```
mkdir advincal/static/quests
```
run local instance
```
flask run
```
virtualenv setup
```
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
```
flask setup
```
python -m pip install Flask
python -m pip install python-dotenv
```
edit `.flaskenv`:
```
FLASK_APP=advencal
SECRET_KEY=whatever
```
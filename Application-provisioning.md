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
flask init-db
```
initialize db data
```
DELETE FROM user;

INSERT INTO user (username, password, admin) VALUES ('test', 'pbkdf2:sha256:260000$sYkhG3loTa47wStO$8efeff0910d0a3692b6f2c67dd93029a41cf2e1c7ad7a1b3fac54d95950d222e', true);

DELETE FROM day;

INSERT INTO day (id, day_no, quest, quest_answer)
VALUES
(1, 17, NULL, NULL),
(2, 2, 'Ile to dwa dodać dwa?', 'cztery'),
(3, 15, NULL, NULL),
(4, 8, NULL, NULL),
(5, 24, NULL, NULL),
(6, 9, NULL, NULL),
(7, 19, NULL, NULL),
(8, 6, NULL, NULL),
(9, 11, NULL, NULL),
(10, 22, NULL, NULL),
(11, 4, NULL, NULL),
(12, 14, NULL, NULL),
(13, 18, NULL, NULL),
(14, 5, NULL, NULL),
(15, 21, NULL, NULL),
(16, 7, NULL, NULL),
(17, 20, NULL, NULL),
(18, 13, NULL, NULL),
(19, 10, NULL, NULL),
(20, 1, NULL, NULL),
(21, 23, NULL, NULL),
(22, 16, NULL, NULL),
(23, 3, NULL, NULL),
(24, 12, NULL, NULL);
```
create quests dir
```
mkdir advincal/static/quests
```
run local instance
```
flask run
```
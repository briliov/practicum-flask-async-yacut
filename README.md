# YaCut

<!-- TECH_STACK:START layout="inline" -->
<p>
  <a href="https://github.com/briliov?tab=repositories&topic=python"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/python.svg" alt="PYTHON" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=flask"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/flask.svg" alt="FLASK" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=aiohttp"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/aiohttp.svg" alt="AIOHTTP" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=pytest"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/pytest.svg" alt="PYTEST" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=swagger"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/swagger.svg" alt="SWAGGER" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=postman"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/postman.svg" alt="POSTMAN" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=sqlalchemy"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/sqlalchemy.svg" alt="SQLALCHEMY" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=sqlite"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/sqlite.svg" alt="SQLITE" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=git"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/git.svg" alt="GIT" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=html5"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/html5.svg" alt="HTML5" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=css"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/css.svg" alt="CSS" vspace="4" hspace="3"></a>
  <a href="https://github.com/briliov?tab=repositories&topic=bootstrap"><img src="https://raw.githubusercontent.com/briliov/gh-readme-hub/master/assets/badges/bootstrap.svg" alt="BOOTSTRAP" vspace="4" hspace="3"></a>
</p>
<!-- TECH_STACK:END -->


**YaCut** is a URL shortening service.
Additional feature: uploading files to Yandex.Disk with the generation of short links for downloading them.


## How to Run the Project

###

#### Clone the repository and navigate into it

```bash
git clone https://github.com/briliov/async-yacut.git
```

```bash
cd async-yacut
```

#### Create and activate a virtual environment

```bash
python3 -m venv venv
```

##### Linux | Mac

```bash
source venv/bin/activate
```

#### Windows

```bash
source venv/scripts/activate
```

#### Install dependencies from requirements.txt

```bash
python3 -m pip install --upgrade pip
```

```bash
pip install -r requirements.txt
```

#### Create a `.env` file in the project directory with the following environment variables

```text
# Flask
FLASK_APP=yacut
FLASK_DEBUG=1
SECRET_KEY=your_secret_key_here
DATABASE_URI=sqlite:///db.sqlite3

# Yandex.Disk API credentials
CLIENT_ID=your_client_id_here
CLIENT_SECRET=your_client_secret_here
REDIRECT_URI=https://oauth.yandex.ru/verification_code
YANDEX_DISK_AUTH_TOKEN=your_yandex_disk_token_here
```

#### Create the database and apply migrations

```bash
flask db upgrade
```

#### Run the project

```bash
flask run
```

## How to Run Tests

### 

#### To run the tests, execute the following command

```bash
pytest
```

## API Testing

To test the API endpoints, use the Postman collection located in the `postman_collection/` directory.

* **`POST /api/id/`** — create a new short link.
* **`GET /api/id/<short_id>/`** — retrieve the original link by its short ID.

Import the `.json` file from the `postman_collection` folder into Postman and execute the requests.

---

### Author  [Egor Briliov](https://github.com/briliov)

# YaCut

<!-- TECH_STACK:START layout="inline" -->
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

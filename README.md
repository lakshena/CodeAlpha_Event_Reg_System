# CodeAlpha Event Registration System

A Django project for managing events and event registrations. It includes a Django admin site and a REST API.

## Requirements

- Python 3.12 or later
- Git (optional; you can download the repository as a ZIP from GitHub instead)

## Set up on Windows

Open Command Prompt and either clone the repository or download and extract its ZIP from GitHub. If you cloned it, run:

```cmd
git clone https://github.com/lakshena/CodeAlpha_Event_Reg_System.git
cd CodeAlpha_Event_Reg_System
```

If you downloaded the ZIP, open Command Prompt in the extracted `CodeAlpha_Event_Reg_System` folder (the folder containing `manage.py`) instead.

Create and activate a virtual environment, then install the dependencies:

```cmd
py -m venv .venv
.venv\Scripts\activate
py -m pip install -r requirements.txt
py -m pip install python-dotenv
```

The project reads its Django secret key from a `.env` file in the project folder. Create a local development key:

```cmd
echo secret_key_django=local-development-key > .env
```

Create the database tables, make an admin account, and start the development server:

```cmd
py manage.py migrate
py manage.py createsuperuser
py manage.py runserver
```

Enter a username and password when prompted. Password characters are not displayed while typing. To start the server another time, open Command Prompt in the project folder, activate the environment with `.venv\Scripts\activate`, and run `py manage.py runserver`.

If `py` is not recognized, try `python` in its place. If the `git` command is not recognized, install Git for Windows or use the ZIP download option.

## Use the admin site

With the server running, open <http://127.0.0.1:8000/admin/> and sign in with the superuser account you created. Use **Events → Add** to create events. The admin site can also manage registrations and users.

The root address <http://127.0.0.1:8000/> displays a welcome message. The API status endpoint is <http://127.0.0.1:8000/api/>.

## API

The API accepts and returns JSON. You can try the public GET routes in a browser:

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/api/events/` | List events |
| `GET` | `/api/events/<event_id>/` | Get one event |
| `POST` | `/api/register/` | Create a user; provide `username`, `password`, and optional `email` |
| `POST` | `/api/auth/login/` | Log in with `username` and `password` to get an auth token |
| `POST` | `/api/events/<event_id>/register/` | Register the logged-in user for an event |
| `GET` | `/api/my-registrations/` | List the logged-in user's registrations |
| `DELETE` | `/api/my-registrations/<registration_id>/` | Cancel one of the logged-in user's registrations |

Registration, listing your registrations, and cancellation require a token. Send it in the request header as `Authorization: Token <token>`. For example, after creating a user at `/api/register/`, use the token from the response to register for an event:

```http
POST /api/events/1/register/
Authorization: Token <token>
```

Replace `1` with an existing event ID. Create events in the admin site first. Registration fails if the event is full or the user is already registered.

## Notes

- The project uses SQLite; migrations create `db.sqlite3` locally.
- `.env` and the local database are excluded from Git. Do not use the example development key or Django's development server in production.

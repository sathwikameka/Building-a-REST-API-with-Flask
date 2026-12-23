# REST API using Flask

## About the Project
This project is a basic REST API developed using Python and Flask. It allows users to perform CRUD (Create, Read, Update and Delete) operations on user information through HTTP requests.

## Features
- Add new users using POST.
- Retrieve user details using GET.
- Update existing user information using PUT.
- Delete users using DELETE.
- Send and receive data in JSON format.
- Handle requests for users that do not exist.

## Technologies Used
- Python 3
- Flask
- Postman
- VS Code

## API Endpoints

| HTTP Method | Endpoint | Operation |
|---|---|---|
| GET | `/users` | Retrieve all users |
| POST | `/users` | Add a new user |
| PUT | `/users/<user_id>` | Update user details |
| DELETE | `/users/<user_id>` | Delete a user |

## How to Run

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Install Flask:

```bash
pip install flask
```

4. Run the application:

```bash
python restapi.py
```

5. The Flask server starts at:

```text
http://127.0.0.1:5000
```

6. Open Postman and test the API endpoints using GET, POST, PUT and DELETE requests.

## Learning Outcomes
- Understanding REST APIs.
- Learning HTTP methods.
- Creating API endpoints using Flask.
- Handling JSON requests and responses.
- Performing CRUD operations.
- Testing APIs using Postman.

## Note
User information is stored temporarily in a Python dictionary. Data is lost when the Flask server restarts.

## Project Type
Beginner Python Project

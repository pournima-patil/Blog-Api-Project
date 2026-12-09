# Blog REST API (FastAPI)

A backend RESTful API built with **FastAPI**, **SQLAlchemy**, and **PostgreSQL** supporting user authentication with JWT, blog post CRUD operations, search, and pagination, along with interactive Swagger/OpenAPI documentation.

---

## Tech Stack

- **Framework:** FastAPI
- **Language:** Python 3.x
- **ORM & Database:** SQLAlchemy, PostgreSQL
- **Authentication:** JWT (JSON Web Tokens)
- **API Documentation:** Swagger UI (`/docs`) & ReDoc (`/redoc`)
- **API Testing:** Postman

---

## Key Features

- **Authentication (`auth.py`):** User registration, login, and JWT token generation/verification for protected routes.
- **Database & Models (`database.py`, `models.py`):** SQLAlchemy database session setup and relational models for users and blog posts.
- **Request/Response Validation (`schemas.py`):** Pydantic schemas for clean input validation and structured API responses.
- **CRUD, Search & Pagination (`main.py`):** Create, read, update, and delete blog posts with search and pagination support.

---

## Project Structure

```text
Blog-Api-Project/
├── auth.py        # Authentication & JWT logic
├── database.py    # Database connection & session management
├── main.py        # FastAPI app instance & API endpoints
├── models.py      # SQLAlchemy ORM models
├── schemas.py     # Pydantic request/response schemas
└── README.md
```


Local Setup & Installation
Clone the repository

Bash
git clone [https://github.com/pournima-patil/Blog-Api-Project.git](https://github.com/pournima-patil/Blog-Api-Project.git)
cd Blog-Api-Project
Create and activate a virtual environment

Bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
Install dependencies

Bash
pip install fastapi uvicorn sqlalchemy psycopg2-binary python-jose passlib[bcrypt]
Configure database & environment variables

Set your PostgreSQL connection URL and JWT secret key in database.py / auth.py (or via environment variables) before starting the server.

Run the development server

Bash
uvicorn main:app --reload
Interactive API Docs
Once the server is running:

Swagger UI: http://127.0.0.1:8000/docs

ReDoc: http://127.0.0.1:8000/redoc

For protected endpoints, pass the JWT token in the Authorization header:

HTTP
Authorization: Bearer <your_jwt_token>

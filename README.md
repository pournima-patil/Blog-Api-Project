# Blog REST API (FastAPI)

A backend RESTful API developed using **Python, FastAPI, SQLAlchemy, and PostgreSQL**. This project provides secure user authentication using JWT, blog post CRUD operations, search functionality, and pagination with interactive Swagger/OpenAPI documentation.

## Tech Stack

- **Language:** Python 3.x
- **Framework:** FastAPI
- **ORM:** SQLAlchemy
- **Database:** PostgreSQL
- **Authentication:** JWT (JSON Web Tokens)
- **Validation:** Pydantic
- **API Documentation:** Swagger UI and ReDoc
- **API Testing:** Postman

## Key Features

- **User Authentication:** User registration and login with JWT token generation and verification.
- **Secure API Endpoints:** Authentication-based access to protected routes.
- **Blog CRUD Operations:** Create, retrieve, update, and delete blog posts.
- **Search Functionality:** Search blog posts using supported search parameters.
- **Pagination:** Retrieve blog posts in organized pages.
- **Database Integration:** PostgreSQL database integration using SQLAlchemy ORM.
- **Data Validation:** Pydantic schemas for request and response validation.
- **API Documentation:** Interactive API documentation using Swagger UI and ReDoc.

## Project Structure

```text
Blog-Api-Project/
├── auth.py        # Authentication and JWT logic
├── database.py    # Database connection and session management
├── main.py        # FastAPI application and API endpoints
├── models.py      # SQLAlchemy database models
├── schemas.py     # Pydantic request and response schemas
└── README.md
```

## Local Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/pournima-patil/Blog-Api-Project.git
cd Blog-Api-Project
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy psycopg2-binary python-jose passlib[bcrypt] pydantic
```

### 5. Configure Database and Environment Variables

Configure your PostgreSQL database connection and JWT secret key in the appropriate configuration files or environment variables.

Do not commit database passwords, secret keys, or other sensitive credentials to GitHub.

### 6. Run the Development Server

```bash
uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000/
```

## API Documentation

Once the development server is running, access the interactive API documentation:

- **Swagger UI:** http://127.0.0.1:8000/docs
- **ReDoc:** http://127.0.0.1:8000/redoc

## API Authentication

For protected endpoints, include your JWT access token in the Authorization header:

```http
Authorization: Bearer <your_jwt_token>
```

## Testing

API endpoints can be tested using Postman and the built-in Swagger UI documentation.

## Author

**Pournima Patil**

Python Backend Developer | FastAPI | Django | REST APIs

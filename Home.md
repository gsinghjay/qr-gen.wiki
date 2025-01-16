# HCCC QR Code Generator - Wiki

## 1. Project Overview

### Purpose

The HCCC QR Code Generator is a full-stack web application designed to create and manage both static and dynamic QR codes. The primary purpose of this project is to provide a robust, scalable, and user-friendly service for generating QR codes that can be used in a variety of applications, such as marketing campaigns, event management, and information sharing.

### Goals

1. **User Authentication:** Implement a secure and reliable user authentication system using JWT (JSON Web Tokens) to manage user access and permissions.
    
```3:4:.env.example
SECRET_KEY=change_this_in_production
JWT_SECRET_KEY=change_this_in_production
```

2. **QR Code Generation:** Develop functionality to generate both static and dynamic QR codes. Static QR codes will directly encode the provided data, while dynamic QR codes will link to a URL that can be updated, allowing for flexible content management.
    
```17:17:pyproject.toml
qrcode = "^7.4.2"
```

3. **Data Persistence:** Utilize a PostgreSQL database to store user information, QR code data, and tracking information for dynamic QR codes. The database schema will be managed using SQLAlchemy ORM and Alembic for migrations.
    
```18:26:docker-compose.yml
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

```

    
```46:49:docker-compose.yml
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=qr_code_test_db
```

    
```12:13:pyproject.toml
flask-sqlalchemy = "^3.1.1"
flask-migrate = "^4.0.5"
```

4. **Scalability:** Design the application to handle a large number of users and QR code generation requests efficiently. This includes optimizing database queries, implementing caching mechanisms, and ensuring the application can be easily scaled horizontally.
5. **Maintainability:** Write clean, well-documented, and modular code that adheres to industry best practices. The project will enforce code quality through the use of tools like Black, Ruff, and MyPy.
    
```29:31:pyproject.toml
black = "^23.12.1"
mypy = "^1.7.1"
ruff = "^0.1.9"
```

6. **Testability:** Develop a comprehensive test suite that covers all critical components of the application, including unit tests, integration tests, and end-to-end tests. The goal is to achieve 100% code coverage to ensure the reliability and stability of the application.
    
```8:8:run_tests.sh
done
```

7. **Deployment:** Containerize the application using Docker to ensure consistent and reproducible deployments across different environments. The application will be orchestrated using Docker Compose for local development and testing.
    
```1:39:Dockerfile
# Use Python 3.9 slim image
FROM python:3.9-slim

# Set environment variables
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    POETRY_VERSION=1.7.1 \
    POETRY_HOME="/opt/poetry" \
    POETRY_VIRTUALENVS_CREATE=false

# Add Poetry to PATH
ENV PATH="$POETRY_HOME/bin:$PATH"

# Install system dependencies
RUN apt-get update && apt-get install -y \
    curl \
    netcat-traditional \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Install Poetry
RUN curl -sSL https://install.python-poetry.org | python3 -

# Set working directory
WORKDIR /app

# Copy project files
COPY pyproject.toml poetry.lock ./
COPY app/ ./app/
COPY scripts/ ./scripts/
COPY migrations/ ./migrations/
COPY static/ ./static/

# Install dependencies
RUN poetry install --no-interaction --no-ansi

# Set entrypoint
ENTRYPOINT ["scripts/entrypoint.sh"]

```

    
```1:76:docker-compose.yml
version: '3.8'

services:
  web:
    build: .
    volumes:
      - .:/app
      - db_backups:/app/backups
    ports:
      - "5000:5000"
    environment:
      - FLASK_APP=app/__init__.py
      - FLASK_ENV=development
      - PYTHONPATH=/app
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  db:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data/
      - db_backups:/backups
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=qr_code_db
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  db_test:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=qr_code_test_db
    ports:
      - "5433:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  pgadmin:
    image: dpage/pgadmin4:latest
    environment:
      - PGADMIN_DEFAULT_EMAIL=admin@admin.com
      - PGADMIN_DEFAULT_PASSWORD=admin
      - PGADMIN_CONFIG_SERVER_MODE=False
    ports:
      - "5050:80"
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    depends_on:
      - db
      - db_test

volumes:
  postgres_data:
  pgadmin_data:
  db_backups:

```

8. **Security:** Implement security best practices to protect user data and prevent common web application vulnerabilities. This includes using HTTPS, validating user input, and securely storing sensitive information.
9. **Documentation:** Create comprehensive documentation that covers the project's architecture, development setup, API endpoints, and usage instructions. This will help new developers, including interns, to quickly understand and contribute to the project.
10. **CI/CD:** Implement a robust CI/CD pipeline to automate the testing, building, and deployment processes. This will ensure that changes are thoroughly tested and deployed in a consistent and reliable manner.
    
```97:114:pyproject.toml
[tool.semantic_release]
version_variables = ["app/__init__.py:__version__"]
commit_parser = "angular"
upload_to_vcs_release = true
build_command = "pip install poetry && poetry build"
version_source = "commit"
major_on_zero = false
branch = "main"
changelog_sections = [
    "feature",
    "fix",
    "breaking",
    "documentation",
    "performance",
    "refactor"
]
commit_author = "semantic-release <semantic-release@example.com>"

```



## Project Setup Guide

### Development Environment

The HCCC QR Code Generator project uses Docker to create a consistent and isolated development environment. This means you won't have to worry about manually installing and configuring dependencies on your local machine. Everything runs inside Docker containers.

#### Prerequisites

Before you start, make sure you have the following installed on your system:

*   **Docker:** You'll need Docker Engine to build and run the application containers.
*   **Docker Compose:** This tool simplifies the management of multi-container Docker applications.

You can verify your installation by running `docker --version` and `docker-compose --version` in your terminal.

#### Setting Up the Environment

1. **Clone the Repository:**

    First, clone the project repository to your local machine using Git:

    ```bash
    git clone <repository-url>
    cd hccc_qr-gen
    ```

    
    
```35:36:README.md
git clone <repository-url>
cd hccc_qr-gen
```


2. **Environment Variables:**

    Create a `.env` file in the project's root directory by copying the provided example file:

    ```bash
    cp .env.example .env
    ```

    
    
```51:51:README.md
cp .env.example .env
```


    Open the `.env` file and update the following variables according to your local setup:

    *   `SECRET_KEY`: A secret key used for securing sessions.
    *   `JWT_SECRET_KEY`: A secret key used for JWT token generation.
    *   `DATABASE_URL`: The connection string for the PostgreSQL database.
    *   `TEST_DATABASE_URL`: The connection string for the test database.

    
    
```3:4:.env.example
SECRET_KEY=change_this_in_production
JWT_SECRET_KEY=change_this_in_production
```


    
    
```5:6:.env.example
DATABASE_URL=postgresql://postgres:password@db:5432/qr_code_db
TEST_DATABASE_URL=postgresql://postgres:password@db_test:5432/qr_code_test_db
```


3. **Start the Development Environment:**

    Use Docker Compose to build and start the development environment:

    ```bash
    docker-compose up -d
    ```

    
    
```57:57:README.md
docker-compose up -d
```


    This command will:

    *   Build the Docker images for the web application and database.
    *   Start the containers for the web application, PostgreSQL database, and pgAdmin.
    *   The `-d` flag runs the containers in detached mode (in the background).

    
    
```1:42:docker-compose.yml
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
```


4. **Database Migrations:**

    After the containers are up and running, apply the database migrations to create the necessary tables:

    ```bash
    docker-compose exec web poetry run flask db upgrade
    ```

    
    
```62:62:README.md
docker-compose exec web poetry run flask db upgrade
```


    This command executes the `flask db upgrade` command inside the `web` container, which runs the Alembic migrations defined in the project.

    
    
```13:13:pyproject.toml
flask-migrate = "^4.0.5"
```


### Code Repository

The project's codebase is hosted on GitHub, using Git for version control. Here's a breakdown of the repository structure and how to work with it:

#### Branching Strategy

The project follows a simplified Gitflow branching model:

*   **main:** The main branch represents the production-ready code. This branch should always be stable and deployable.
*   **Feature Branches:** For new features or bug fixes, create a new branch from `main` using the format `feature/feature-name` or `fix/bug-fix-name`.

#### Making Changes

1. **Create a Feature Branch:**

    Before making any changes, create a new feature branch from the `main` branch:

    ```bash
    git checkout main
    git pull origin main
    git checkout -b feature/your-feature-name
    ```

2. **Make Your Changes:**

    Implement your feature or bug fix, making sure to follow the project's coding standards and guidelines.

3. **Run Tests:**

    Before committing your changes, run the test suite to ensure that your code doesn't introduce any regressions:

    ```bash
    docker-compose exec web poetry run pytest -v
    ```

    
    
```76:76:README.md
docker-compose exec web poetry run pytest -v
```


    This command runs the tests inside the `web` container using `pytest`. The `-v` flag provides verbose output.

4. **Run Code Quality Checks:**

    The project uses several tools to enforce code quality:

    *   **Black:** Formats the code automatically.
    *   **Ruff:** Checks for code style and common errors.
    *   **MyPy:** Performs static type checking.

    Run these checks using the following commands:

    ```bash
    docker-compose exec web poetry run black .
    docker-compose exec web poetry run ruff check .
    docker-compose exec web poetry run mypy .
    ```

    
    
```85:91:README.md
docker-compose exec web poetry run black .

# Check code style and common errors
docker-compose exec web poetry run ruff check .

# Type checking
docker-compose exec web poetry run mypy .
```


    Make sure to fix any issues reported by these tools before committing your changes.

5. **Commit Your Changes:**

    Commit your changes with a clear and descriptive commit message following the Angular commit message conventions:

    ```bash
    git add .
    git commit -m "feat(your-feature): add a brief description of your feature"
    ```

    
    
````143:168:README.md
This project follows the [Angular commit message conventions](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#commit). Each commit message should be structured as follows:

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

Types:
- feat: A new feature
- fix: A bug fix
- docs: Documentation only changes
- style: Changes that do not affect the meaning of the code
- refactor: A code change that neither fixes a bug nor adds a feature
- perf: A code change that improves performance
- test: Adding missing tests or correcting existing tests
- chore: Changes to the build process or auxiliary tools

Examples:
```bash
feat(auth): add JWT token refresh endpoint
fix(db): handle connection timeout errors
docs(api): update authentication endpoints documentation
```
````


6. **Push Your Changes:**

    Push your feature branch to the remote repository:

    ```bash
    git push -u origin feature/your-feature-name
    ```

7. **Create a Pull Request:**

    Go to the GitHub repository and create a pull request from your feature branch to the `main` branch. Provide a detailed description of your changes and any relevant context.

8. **Code Review:**

    A team member will review your code, provide feedback, and either approve or request changes. Address any feedback and update your pull request accordingly.

9. **Merge Your Changes:**

    Once your pull request is approved, it can be merged into the `main` branch.

#### Keeping Your Branch Up-to-Date

While working on your feature branch, it's important to keep it up-to-date with the `main` branch to avoid merge conflicts:

```bash
git checkout feature/your-feature-name
git pull origin main
```

This will fetch the latest changes from `main` and merge them into your feature branch. Resolve any merge conflicts that arise.


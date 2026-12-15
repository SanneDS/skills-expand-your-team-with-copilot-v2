# Development Guide

## Initial Setup

This project is best developed using GitHub Codespaces, which provides a consistent development environment with all the necessary tools pre-configured.

### Setting up your development environment

1. Open the repository in a codespace
2. Wait for the container to finish building and installing dependencies
3. Install Python dependencies by running:

   ```bash
   pip install -r src/requirements.txt
   ```

### Dependencies

The project requires the following Python packages:

- FastAPI - Modern web framework for building APIs
- Uvicorn - ASGI server implementation for running the FastAPI application
- PyMongo - MongoDB database driver
- Argon2 packages - Password hashing

These dependencies will be installed when you run `pip install -r src/requirements.txt`. The application also requires MongoDB running on `localhost:27017`; the development container installs and starts it automatically.

## Debugging

### Running the website locally

1. From VS Code's Run and Debug view (Ctrl+Shift+D), select "Launch Mergington WebApp" from the launch configuration dropdown
2. Press F5 or click the green play button to start debugging
3. The website will be available at `http://localhost:8000`
4. The API documentation will be available at `http://localhost:8000/docs`

### Debugging tips

- FastAPI's auto-reload feature will automatically restart the server when you make code changes
- Use the interactive API documentation at `/docs` to test your endpoints

## Usage

### Running the application

1. Install the dependencies:

   ```bash
   pip install -r src/requirements.txt
   ```

2. Run the application:

   ```bash
   python -m uvicorn src.app:app --host 0.0.0.0 --port 8000
   ```

3. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

### API Endpoints

| Method | Endpoint                          | Description                                                     |
| ------ | --------------------------------- | --------------------------------------------------------------- |
| GET    | `/activities`                     | Get activities; optionally filter by `day`, `start_time`, or `end_time` |
| GET    | `/activities/days`                | Get days with scheduled activities                              |
| POST   | `/activities/{activity_name}/signup` | Register a student using `email` and `teacher_username` query parameters |
| POST   | `/activities/{activity_name}/unregister` | Remove a student using the same query parameters            |
| POST   | `/auth/login`                     | Log in with `username` and `password` query parameters          |
| GET    | `/auth/check-session`             | Look up a teacher using a `username` query parameter            |

See the [source README](../src/README.md) for the current teacher login limitation.

> [!IMPORTANT]
> Activity and teacher data are stored in MongoDB and persist across application restarts.

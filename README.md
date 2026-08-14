# FastAPI and Docker

A simple and production-ready **FastAPI application containerized with Docker**. This project demonstrates how to structure a FastAPI backend, manage dependencies, use schemas/models, and run the application using Docker and Docker Compose.

## 🚀 Features

* ⚡ FastAPI-based REST API
* 🐳 Docker containerization
* 🔧 Docker Compose support
* 📦 Dependency management using `requirements.txt`
* 🗂️ Organized project structure
* 🧩 Separate schemas and model modules
* 📝 Logging support
* 🔄 Easy local development and deployment

## 📁 Project Structure

```text
fastapi_and_docker/
│
├── app/
│   ├── __pycache__/
│   ├── main.py
│   ├── schemas.py
│   └── model/
│
├── .gitignore
├── Docker_and_DockerCompose_Guide.md
├── docker-compose.yml
├── Dockerfile
├── logs.txt
├── README.md
└── requirements.txt
```

## 🛠️ Technologies Used

* **Python**
* **FastAPI**
* **Docker**
* **Docker Compose**
* **Pydantic**
* **Uvicorn**

## ⚙️ Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/your-username/fastapi_and_docker.git
cd fastapi_and_docker
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Activate it on Linux/macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the FastAPI application

```bash
uvicorn app.main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

## 📚 API Documentation

FastAPI automatically provides interactive API documentation.

### Swagger UI

```text
http://127.0.0.1:8000/docs
```

### ReDoc

```text
http://127.0.0.1:8000/redoc
```

## 🐳 Run with Docker

Make sure Docker is installed and running.

### Build the Docker image

```bash
docker build -t fastapi-app .
```

### Run the container

```bash
docker run -p 8000:8000 fastapi-app
```

Then open:

```text
http://localhost:8000
```

## 🐳 Run with Docker Compose

To run the project using Docker Compose:

```bash
docker compose up --build
```

To run it in detached mode:

```bash
docker compose up --build -d
```

To stop the containers:

```bash
docker compose down
```

## 🔍 API Testing

After starting the application, visit:

```text
http://localhost:8000/docs
```

You can use the Swagger UI to test available API endpoints directly from your browser.

## 📌 Useful Docker Commands

```bash
# View running containers
docker ps

# View all containers
docker ps -a

# View Docker images
docker images

# View container logs
docker logs <container_name>

# Stop a container
docker stop <container_name>

# Remove a container
docker rm <container_name>
```

## 🎯 Purpose

The main purpose of this project is to learn and demonstrate how a **FastAPI backend can be developed, containerized, and managed using Docker and Docker Compose**.

It can also serve as a starting point for building larger backend applications and microservices.

## 👨‍💻 Author

**Rasidul Hoque Chowdhury**

Computer Science & Engineering
Leading University, Sylhet, Bangladesh

---


# fastapi-with-docker

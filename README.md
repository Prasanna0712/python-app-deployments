Django Hello API (Dockerized & Cloud Deployed)

This repository contains my submission for the BaronTechLab DevOps Intern Task.
The project is a simple Django-based API exposing a single endpoint /api/hello/ that retrieves a message from the database.
The main focus of this task is DevOps fundamentals, including containerization, CI/CD, environment configuration, and cloud deployment.

⚙️ Local Setup (Development)

python -m venv venv
source venv/bin/activate    # Linux/Mac
venv\Scripts\activate       # Windows

pip install -r requirements.txt

Create .env file:
SECRET_KEY=your-secret-key
DEBUG=True
DATABASE_URL=sqlite:///db.sqlite3

Run migrations and server:
python manage.py migrate
python manage.py runserver

🐳 Docker Setup
Build Docker Image
docker build -t django-hello-api .

Run Container
docker run -d -p 8000:8000 --env-file .env django-hello-api

🔁 CI/CD Pipeline (Jenkins)
A Jenkinsfile is included to demonstrate CI/CD automation.
Pipeline Stages:
Checkout source code
Lint code using flake8
Run Django tests
Build Docker image
Deploy application on AWS EC2
This ensures code quality, consistency, and automated deployment.

☁️ Cloud Deployment (AWS)
The application is deployed on AWS EC2 using Docker.
Deployment Highlights:
Ubuntu EC2 instance
Docker & Nginx installed
Environment variables injected at runtime
Gunicorn + Nginx production setup
Database persistence via Docker volume / SQLite


# DevOps Demo Application

## Project Description
A simple Flask web application developed to demonstrate
the integration of DevOps tools and practices.

## Technologies
- Python
- Flask
- Git and GitHub
- Jenkins
- SonarQube
- Trivy
- Docker
- Kubernetes
- Zabbix
- ELK Stack

## Application Endpoints

### Home
GET /

Returns a welcome message and application version.

### Health Check
GET /health

Checks whether the application is running.

## Installation

Install dependencies:

pip install -r requirements.txt

Run the application:

python app.py

## Testing

pytest -v

## Docker

Build the image:

docker build -t devops-demo-app .

Run the container:

docker run -p 5000:5000 devops-demo-app

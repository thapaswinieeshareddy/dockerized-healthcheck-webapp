# Dockerized Health Check Web Application

This project demonstrates how to containerize a simple web application using Docker.
The application exposes a basic endpoint and a health check endpoint which can be used for monitoring service availability.

## Technologies Used
- Python
- Flask
- Docker

## Project Features
- Simple web application built with Flask
- Health check endpoint to verify service availability
- Docker containerization for consistent deployment
- Easy to run locally using Docker

## Project Structure
app.py
Dockerfile
README.md


## Application Endpoints

Main endpoint:
/

Returns a simple message indicating the application is running.

Health check endpoint:
/health

Returns "OK" to indicate that the service is healthy.

## How to Run the Application

### 1. Clone the repository
git clone https://github.com/thapaswinieeshareddy/dockerized-healthcheck-webapp.git


### 2. Navigate to the project directory


cd sre-azure-project


### 3. Build the Docker image


docker build -t sre-project .


### 4. Run the Docker container


docker run -p 5000:5000 sre-project


### 5. Open the application

Open your browser and visit:


http://localhost:5000


Health check endpoint:


http://localhost:5000/health
## Purpose of the Project

This project was created to learn basic DevOps and Site Reliability Engineering concepts such as:

- Containerization using Docker
- Packaging applications for consistent environments
- Creating health check endpoints for service monitoring
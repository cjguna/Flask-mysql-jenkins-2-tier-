🚀 Flask + MySQL CI/CD Project using Jenkins & Docker

This project demonstrates a 2-tier web application built with Flask and MySQL, fully automated using a CI/CD pipeline with Jenkins and Docker Compose.

Whenever code is pushed to GitHub, Jenkins automatically:

Pulls the latest code

Builds Docker images

Deploys the application using Docker Compose

🏗️ Architecture Overview
User
  ↓
Flask Web App (Docker Container)
  ↓
MySQL Database (Docker Container)


CI/CD Flow:

GitHub → Jenkins → Docker Build → Docker Compose → Application Deployment

🛠️ Tech Stack

Frontend: HTML, CSS, jQuery (AJAX)

Backend: Python (Flask)

Database: MySQL

Containerization: Docker, Docker Compose

CI/CD: Jenkins

Version Control: Git & GitHub

📂 Project Structure
flask-mysql-cicd/
├── app.py
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── message.sql
├── requirements.txt
├── templates/
│   └── index.html
└── README.md

⚙️ Application Features

Submit messages via web UI

Messages stored in MySQL database

Dynamic UI updates using AJAX

Fully containerized application

Automated deployment using Jenkins

🐳 Docker Setup
Services Used

Flask App Container

MySQL Database Container

MySQL is initialized automatically using message.sql.

🔁 Jenkins CI/CD Pipeline
Pipeline Stages

Clone GitHub repository

Stop existing containers

Build Docker images

Deploy application using Docker Compose

Jenkinsfile (Summary)
pipeline {
    agent any
    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/YOUR_USERNAME/flask-mysql-cicd.git'
            }
        }
        stage('Stop Old Containers') {
            steps {
                sh 'docker-compose down || true'
            }
        }
        stage('Build & Deploy') {
            steps {
                sh 'docker-compose up -d --build'
            }
        }
    }
}

🚀 How to Run Locally (Without Jenkins)
git clone https://github.com/YOUR_USERNAME/flask-mysql-cicd.git
cd flask-mysql-cicd
docker-compose up -d --build


Open in browser:

http://localhost:5000

🔐 Environment Variables

Configured via docker-compose.yml:

MYSQL_HOST=mysql
MYSQL_USER=flask
MYSQL_PASSWORD=flaskpass
MYSQL_DB=messages_db

📸 Application UI

Modern responsive UI

AJAX-based message submission

MySQL-backed message storage

📌 Prerequisites

Docker

Docker Compose

Jenkins (for CI/CD)

Git

🎯 Learning Outcomes

CI/CD pipeline implementation

Docker & Docker Compose usage

Jenkins automation

Flask–MySQL integration

Real-world DevOps workflow

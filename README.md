📌 Static Website Deployment Using Docker
🚀 Project Overview

This project demonstrates how to deploy a static web application inside a Docker container using Nginx.
The application is fully containerized, lightweight, portable, and production-ready.

🧱 Tech Stack

HTML – Static website

Docker – Containerization

Nginx – Web server

Docker Hub – Image registry

📁 Project Structure
static-app-docker/
├── index.html
├── about.html
├── contact.html
├── Dockerfile
└── README.md

🐳 Dockerfile Explanation
FROM nginx:latest


Uses official lightweight Nginx image.

RUN rm -rf /usr/share/nginx/html/*


Removes default Nginx page.

COPY *.html /usr/share/nginx/html/


Copies static website files.

EXPOSE 80


Exposes container port.

CMD ["nginx", "-g", "daemon off;"]


Runs Nginx in foreground (required for Docker).

⚙️ Build Docker Image
docker build -t static-web-app .

▶ Run Container
docker run -d -p 8080:80 --name static-container static-web-app

🌐 Access Application
http://localhost:8080

📦 Push Image to Docker Hub
docker login
docker tag static-web-app yourusername/static-web-app:v1
docker push yourusername/static-web-app:v1

✅ Key Learnings

Dockerized static application

Nginx web server usage

Image build & container lifecycle

Real-world DevOps workflow

🎯 Use Case

Static websites

Resume hosting

Landing pages

DevOps demos

Interview showcase projects

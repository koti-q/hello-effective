# Hello Effective
Simple web application with Python backend and Nginx reverse proxy, running in Docker containers.

## Architecture
```
Client -> Nginx:80 -> Backend:8080 -> "Hello from Effective Mobile!"
              ↑                ↑
              └ Docker Network ┘
            (internal communication only)
```
**Components:**

Backend: Python HTTP server, listens on port 8080, not accessible from host

Nginx: Reverse proxy, accepts requests on port 80, proxies to backend

Network: Isolated Docker network for service communication

**Technologies**
```
Docker & Docker Compose
Python 3.14 (slim image)
Nginx 1.30 (alpine image)
```

## Quick Start

**Prerequisites**
```
Docker (>= 20.10.0)
Docker Compose (>= 2.0.0)
```
**Steps to Run**

Clone the repository:
```
git clone https://github.com/koti-q/hello-effective.git
cd hello-effective
```

**Start the services:**
    
`docker-compose up -d`

**Check status:**
    
`docker-compose ps`

**Test the application:**
    
`curl http://localhost`

**Expected response:**

`Hello from Effective Mobile!`

#  Docker Assignment 

Objective:

Build, containerize, and deploy a simple application using Docker while following best practices.

## Part 1: Application Setup

Run the  flask app https://github.com/mohanDevOps-arch/flask_Practice.git


<img width="1094" height="629" alt="image" src="https://github.com/user-attachments/assets/3e4642e5-9b71-4523-87d4-5d634da249e9" />


Run it locally first 

<img width="1908" height="652" alt="image" src="https://github.com/user-attachments/assets/6d2c3dc2-8109-434c-9d7b-2c7b34c7ef76" />

---

## Part 2: Dockerfile Creation 

Write a Dockerfile to containerize the application.

Requirements:
- Use an official Python base image.
- Copy application code into the container.
- Install required dependencies (requirements.txt).
- Expose the correct port.
- Define the correct CMD or ENTRYPOINT.

<br>

`nano Dockerfile`

```yaml
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
````
----

### Part 3: Docker Image & Container


**Build Image**

```bash
docker build -t flask-mock-app:v1 .
```

<img width="916" height="383" alt="image" src="https://github.com/user-attachments/assets/30ec944a-9278-4d9e-be7c-00a92a975110" />


------

### Part 4: Docker Compose 

**Create a docker-compose.yml file.**

`nano docker-compose.yaml`

```yaml
version: "3.9"

services:
  flask-app:
    build: .
    container_name: flask-container
    ports:
      - "5000:5000"
    depends_on:
      - mongo
    environment:
      - MONGO_URI=mongodb://mongo:27017/mydb

  mongo:
    image: mongo:6
    container_name: mongo-container
    ports:
      - "27017:27017"
```


**To run the application & Access in the Browser.**

```bash
docker-compose up --build
```


<img width="1911" height="770" alt="image" src="https://github.com/user-attachments/assets/e5782b33-9f53-4e47-a2f6-d89286ec876d" />

<img width="1919" height="512" alt="image" src="https://github.com/user-attachments/assets/92b7fa37-8092-4dd4-a0b6-08c3732af24f" />



**List all Docker Containers**

<img width="890" height="225" alt="image" src="https://github.com/user-attachments/assets/f067578a-d338-49a3-bf78-b9e5eaf4f12f" />




----



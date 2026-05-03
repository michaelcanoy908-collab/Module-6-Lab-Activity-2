# Module 6 Lab Activity 2 - Django Microservices Deployment Using Docker Compose

## Guide Questions

### 1. How does Django support microservices development?
Django can be used to build small, separate applications. Each app can work on its own with its own data and functions, so it can act like a microservice.

### 2. What advantages do containers provide for Django deployment?
Containers keep everything the same everywhere. They include the app and all it needs to run, so there are fewer errors. They are also fast and easy to run and scale.

### 3. How would you enable service-to-service communication?
Services can talk to each other using HTTP requests. In Docker Compose, they can connect using their service names as hostnames.

### 4. How can this setup be scaled using Kubernetes?
Kubernetes helps run many copies of each service to handle more users. It manages traffic, keeps services running, and makes sure everything works smoothly.
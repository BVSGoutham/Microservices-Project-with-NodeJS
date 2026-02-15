E-Commerce Microservices with API Gateway
📌 Project Overview

This project is a Microservices-based E-Commerce Backend System developed using Node.js and Express.

The system follows proper microservices architecture with:

Auth Service (Port 5001)

Product Service (Port 5002)

API Gateway (Port 5000)

JWT Authentication

Role-Based Access Control

Swagger Documentation

Docker & Docker Compose setup

All client requests are handled through the API Gateway.

🏗 Architecture
Client
   |
   v
API Gateway (5000)
   |           |
   v           v
Auth Service   Product Service
(5001)         (5002)


Gateway handles routing and security.

Auth Service manages users and JWT.

Product Service manages product CRUD operations.

🛠 Tech Stack

Node.js

Express

MongoDB

JWT (jsonwebtoken)

bcryptjs

http-proxy-middleware

Swagger (OpenAPI)

Docker

Docker Compose

🔐 Features
✅ Auth Service

User Registration

User Login

Password Hashing

JWT Generation

✅ Product Service

Create Product

Get All Products

Get Product by ID

Update Product

Delete Product

✅ API Gateway

Centralized routing

JWT validation

Role-based authorization

Blocks unauthorized access

✅ Role-Based Access

Only logged-in users can create/update products

Only ADMIN can delete products

✅ Swagger Documentation

Available at:

http://localhost:5000/api-docs

✅ Dockerized Setup

All services run using docker-compose

Single command to start entire system

🚀 How to Run (Docker Method - Recommended)
1️⃣ Install Docker Desktop

Make sure Docker Desktop is running.

2️⃣ Run Project

From root folder:

docker compose up --build


To run in background:

docker compose up -d

🧪 Testing APIs

All requests must go through:

http://localhost:5000

🔹 Register
POST /auth/register

🔹 Login
POST /auth/login

🔹 Create Product
POST /products


Header:

Authorization: Bearer <token>

🔹 Delete Product (Admin Only)
DELETE /products/{id}

📂 Project Structure
microservices-project/
│
├── auth-service/
│   ├── server.js
│   ├── Dockerfile
│
├── product-service/
│   ├── server.js
│   ├── Dockerfile
│
├── api-gateway/
│   ├── server.js
│   ├── Dockerfile
│
└── docker-compose.yml

🎯 Learning Outcomes

Through this project, I learned:

How microservices architecture works

Why API Gateway is required

How JWT authentication works in distributed systems

Role-based access control

Swagger API documentation

Dockerizing backend services

Using docker-compose for multi-container setup





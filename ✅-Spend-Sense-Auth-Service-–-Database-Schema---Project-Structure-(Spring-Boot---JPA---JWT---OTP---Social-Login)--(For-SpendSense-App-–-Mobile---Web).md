# 🛡️ SpendSense — Auth Service Architecture (Spring Boot + JPA + JWT + OTP + Social Login)

**A clean, scalable, industry-level authentication service supporting:**

* Mobile + Web

* OTP-based login (no password)

* Google / Facebook social login

* JWT access + refresh tokens

* Multi-device support

* Secure rate limiting for OTP

* Production-ready DB schema

## 🚀 Technical Requirements
* Framework: Spring Boot 3.x.x ⚡
* Language: Java 23 ☕
* Build Tool: Maven 🧰 
* Database: MySQL 🐬
* ORM / JPA: Hibernate 🐅, Spring Data JPA 📦
* Caching / Temporary Storage: Redis 🗄️, Caffeine ☕ (for OTP expiry or rate-limiting)
* Message Service for OTP: Twilio 📲 (free tier), Firebase Cloud Messaging 🔔, Amazon SNS 📨 free tier, or open-source alternatives like Apache Camel + SMTP server
* Authentication: JWT 🔑 (io.jsonwebtoken – jjwt library)
* Social Login: OAuth2 🌐 with Spring Security, Spring Social (Google 🌍, Facebook 📘)
* Logging: Logback 📝 (default in Spring Boot), SLF4J 🛠️
* API Documentation: Swagger / SpringDoc OpenAPI 📖
* Testing: JUnit 5 🧪, Mockito 🧩, Spring Boot Test 🧰
* Containerization / Deployment: Docker 🐳, Docker Compose 🧩 (optional at start)

## 📒 📑 Table of Contents

*  🏗️ Architecture Summary

*  🗄️ Database Schema

*  🧱 Backend Project Structure

*  🔥 API Endpoints (With Explanation)

*  🔐 Authentication Flow

*  🔁 Refresh Token Flow

*  📝 Notes & Best Practices

## 🏗️ Architecture Summary
Mobile / Web App  
      ⬇  
API Gateway  
      ⬇  
AUTH-SERVICE  
      ⬇  
MySQL (Users, Sessions, OTPs, Tokens)
Redis (OTP Cache + Rate Limit)
JWT Tokens (Stateless Auth)


## 🗄️  Database Schema
### 1. Users:-

* `id BIGINT(PK) AUTO_INCREMENT Unique user ID`
* `phone_number VARCHAR(15) NOT NULL Primary login identifier`
* `email VARCHAR(100) NULL Optional user email`
* `name VARCHAR(100) NULL User's display name`
* `social_provider VARCHAR(50) NULL Social login provider (GOOGLE/FACEBOOK)`
* `social_id VARCHAR(255) NULL ID from social provider`
* `created_at DATETIME NOT NULL Record creation timestamp`
* `updated_at DATETIME NOT NULL Last updated timestamp`



### 2. otp_requests

* `id BIGINT(PK) AUTO_INCREMENT Unique OTP record ID`
* `user_id BIGINT NOT NULL Foreign key → users(id)`
* `otp_code VARCHAR(6) NOT NULL Generated OTP`
* `expiry_time DATETIME NOT NULL OTP expiration timestamp`
* `is_used BOOLEAN DEFAULT FALSE True if OTP has been used`
* `created_at DATETIME NOT NULL Record creation timestamp`

### 3. Social Login Providers Table (if you want separate table for flexibility)

* `id BIGINT(PK) AUTO_INCREMENT Unique provider ID`
* `user_id BIGINT NOT NULL Foreign key → users(id)`
* `provider_name VARCHAR(50) NOT NULL Provider name (GOOGLE/FACEBOOK)`
* `provider_user_id VARCHAR(255) NOT NULL ID from social provider`
* `access_token VARCHAR(512) NULL Access token from provider`
* `refresh_token VARCHAR(512) NULL Refresh token from provider`
* `created_at DATETIME NOT NULL Record creation timestamp`
* `updated_at DATETIME NOT NULL Last updated timestamp`

### 4. JWT Tokens Table

* `id BIGINT(PK) AUTO_INCREMENT Unique token ID`
* `user_id BIGINT NOT NULL Foreign key → users(id)`
* `access_token VARCHAR(512) NOT NULL JWT access token`
* `refresh_token VARCHAR(512) NOT NULL JWT refresh token`
* `expires_at DATETIME NOT NULL Token expiration timestamp`
* `created_at DATETIME NOT NULL Record creation timestamp`

## 🧱  Backend Project Structure
src/main/java/com/spendsense/auth/
│
├── config/
│   ├── SwaggerConfig.java
│   ├── CorsConfig.java
│   ├── JwtConfig.java
│
├── controller/
│   ├── AuthController.java
│   ├── OtpController.java
│
├── dto/
│   ├── LoginRequestDTO.java
│   ├── VerifyOtpDTO.java
│   ├── GoogleLoginDTO.java
│   ├── FacebookLoginDTO.java
│   ├── JwtResponseDTO.java
│
├── entity/
│   ├── User.java
│   ├── OtpRequest.java
│   ├── UserSession.java
│
├── repository/
│   ├── UserRepository.java
│   ├── OtpRepository.java
│   ├── UserSessionRepository.java
│
├── security/
│   ├── JwtUtil.java
│   ├── JwtFilter.java
│   ├── CustomUserDetailsService.java
│
├── service/
│   ├── OtpService.java
│   ├── UserService.java
│   ├── SocialAuthService.java
│   ├── SessionService.java
│
└── SpendSenseAuthApplication.java


## 🔥  API Endpoints
📌 **1. Request OTP**

POST /api/v1/auth/request-otp

Use:
Send OTP to a phone number (login or signup).

📌 **2. Verify OTP + Login**

POST /api/v1/auth/verify-otp

Use:
Verify OTP → generate access token + refresh token → create a new user if not found.

📌 **3. Google Login (OAuth)**

POST /api/v1/auth/google

Use:
Verify Google token → login/signup → return JWT tokens.

📌 **4. Facebook Login**

POST /api/v1/auth/facebook

Use:
Verify FB token → login/signup → return tokens.

📌 **5. Refresh JWT Token**

POST /api/v1/auth/refresh

Use:
Client sends refresh token → new JWT access token returned.
Used when access token expires.

📌 **6. Logout**

POST /api/v1/auth/logout

Use:
Invalidate refresh token + delete session.

📌 **7. Get Current User Profile**

GET /api/v1/auth/me

Use:
Return user details from JWT token.

## 🔐  Authentication Flow (OTP)
User enters phone → Request OTP  
      ⬇  
OTP generated → saved in DB/Redis → SMS sent  
      ⬇  
User enters OTP → verify  
      ⬇  
If valid → generate (access + refresh token)  
      ⬇  
Session created in user_sessions table  
      ⬇  
Client stores tokens  

## 🔁  Refresh Token Flow
Access token expires (15–30 mins)
        ⬇  
Client sends refresh token  
        ⬇  
Server validates session  
        ⬇  
New access token issued  

## 📝  Notes & Best Practices
✔ OTPs should NEVER be stored in plain text
✔ Use Redis for fast OTP storage (optional)
✔ JWT should be short-lived (15 minutes)
✔ Refresh tokens must be stored hashed
✔ Google/Facebook tokens must be verified server side
✔ Each device should have its own session






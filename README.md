# Resume Builder

A resume builder application backend built with Spring Boot and MongoDB, with JWT authentication, email notifications and Razorpay payments for premium features.

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

## Overview

Resume Builder lets a user create and manage their resumes through a set of REST APIs. Users register and log in securely, verify their email, and can then save, update and delete resumes. Profile images can be uploaded, and premium features are unlocked through a Razorpay payment flow. Data is stored in MongoDB, which suits the flexible structure of resume content.

## Features

- User registration and login with Spring Security and JWT authentication
- Email verification, resend verification, and forgot/reset password using an email service (Spring Mail)
- Resume management — create, update, list and delete resumes for the logged-in user
- Profile image upload with Cloudinary
- Premium subscription payments with Razorpay — create an order, verify the payment and check subscription status
- Global exception handling with consistent API responses
- Input validation with Spring Validation

## Tech Stack

- **Language:** Java 21
- **Framework:** Spring Boot 3.5.8 (Spring Web, Spring Data MongoDB, Spring Security, Spring Mail, Spring Validation)
- **Database:** MongoDB
- **Authentication:** JWT (jjwt)
- **Payments:** Razorpay
- **Image storage:** Cloudinary
- **Build tool:** Maven (wrapper included)
- **Other:** Lombok

## Project Structure

```text
src/main/java/com/satish/resumebuilderapi/
├── config/      # Security and Cloudinary configuration
├── controller/  # REST controllers (auth, resume, payment, upload)
├── dto/         # Request and response DTOs
├── filter/      # JWT authentication filter
├── model/       # MongoDB documents (User, Resume, PaymentOrder)
├── repository/  # Spring Data MongoDB repositories
├── service/     # Business logic (auth, resume, payment, email, upload)
└── util/        # JWT utility and application constants
```

## Getting Started

### Prerequisites

- Java 21
- MongoDB
- Maven (or use the included Maven wrapper)
- Accounts/keys for Razorpay, Cloudinary and an SMTP mail service

### Clone the repository

```bash
git clone https://github.com/satish-ctrl/resume-builder.git
cd resume-builder
```

### Configuration

Create `src/main/resources/application.properties` and add the properties the code expects, with your own values:

```properties
spring.application.name=resume-builder-api
spring.data.mongodb.uri=<your-mongodb-connection-string>
spring.data.mongodb.database=<your-database-name>

jwt.secret=<a-long-random-secret>
jwt.expiration=<token-expiration-in-milliseconds>

spring.mail.host=<your-smtp-host>
spring.mail.port=<your-smtp-port>
spring.mail.username=<your-mail-username>
spring.mail.password=<your-mail-password>
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
spring.mail.properties.mail.smtp.from=<your-from-email>

razorpay.key.id=<your-razorpay-key-id>
razorpay.key.secret=<your-razorpay-key-secret>

cloudinary.cloud-name=<your-cloudinary-cloud-name>
cloudinary.api-key=<your-cloudinary-api-key>
cloudinary.api-secret=<your-cloudinary-api-secret>
```

### Run the application

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

## API Endpoints

### Authentication (`/api/auth`)

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in and receive a JWT |
| GET | `/api/auth/verify-email` | Verify a user's email |
| POST | `/api/auth/resend-verification` | Resend the verification email |
| POST | `/api/auth/forgot-password` | Request a password reset email |
| POST | `/api/auth/reset-password` | Reset the password |
| GET | `/api/auth/profile` | Get the logged-in user's profile |

### Resumes (`/api/resumes`)

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/resumes` | Save a resume |
| PUT | `/api/resumes/{id}` | Update a resume |
| GET | `/api/resumes` | List the user's resumes |
| DELETE | `/api/resumes/{id}` | Delete a resume |

### Payments (`/api/payment`)

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/payment/create-order` | Create a Razorpay order |
| POST | `/api/payment/verify` | Verify a payment |
| GET | `/api/payment/subscription-status` | Check premium subscription status |

### Upload

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/upload-image` | Upload a profile image |

## Author

**Satish Chand**

- GitHub: https://github.com/satish-ctrl
- LinkedIn: https://www.linkedin.com/in/satish-chand250
- Email: satishchand3536@gmail.com

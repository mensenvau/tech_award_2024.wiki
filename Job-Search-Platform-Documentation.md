**Welcome to the documentation for the Job Search Platform!**

This platform aggregates job listings from Telegram channels and external job boards, standardizes them using AI, and provides users with a powerful tool to search for both long-term and short-term job opportunities. Employers can also post jobs directly on the platform. Below is an overview of the platform's features, technical architecture, and integrations.

---

## Table of Contents

1. [Functional Requirements](./Functional-Requirements)
2. [Non-Functional Requirements](./Non-Functional-Requirements)
3. [Technology Stack](./Technology-Stack)
4. [Integrations](./Integrations)
5. [Authentication](./Authentication)

---

## Overview of the Platform

The platform serves as a **unified job search solution** where job listings are collected from various sources like Telegram channels, groups, and external job boards. Listings are then standardized using AI for consistency, and presented to users in an intuitive and easy-to-use interface. Employers also have the option to post jobs directly on the platform and manage applications.

---

## Key Features

- **Automated Job Aggregation**: Collect job listings from Telegram and other job websites, then format them into a consistent structure for easier browsing and filtering.
  
- **AI-Powered Job Standardization**: Use machine learning models to standardize job listings and eliminate duplicates, ensuring users always see relevant, unique listings.

- **Short-Term Job Search**: Users can find and apply for short-term jobs (1 to 7 days) with immediate response and confirmation.

- **Smart Notifications**: Personalized job alerts sent to users based on their preferences and location, delivered in real-time via push notifications or Telegram.

- **User Profiles and Dashboard**: Job seekers can create profiles, track their applications, and save jobs, while employers can post jobs, track candidates, and manage their listings.

- **Direct Job Posting for Employers**: Employers can easily post jobs and pay for promotions or featured listings through secure payment gateways.

---

## Technical Overview

The platform is built with a modern technology stack to ensure scalability, performance, and ease of maintenance. Here is a high-level overview of the architecture:

### Backend:
- **Node.js & Express**: The core backend services are built using Node.js and Express, providing APIs for job data collection, processing, and user management.
  
- **Python**: Machine learning models for job standardization and classification are implemented in Python.

- **MySQL**: A robust relational database is used to store job listings, user profiles, and application data.

### Frontend:
- **Next.js & React**: A responsive and user-friendly interface built using React and Next.js, ensuring fast and efficient page rendering.

- **HTML5/CSS3**: Standard web technologies are used for front-end development to provide cross-device compatibility.

---

## Integrations

The platform integrates with multiple external services to enhance functionality and ensure smooth operations:

- **Telegram API**: For collecting job posts from Telegram channels and sending notifications.
- **Eskiz.uz**: SMS-based authentication for user registration and login.
- **Click and Payme**: Payment gateways for handling employer payments and job promotion services.
- **Google Maps API**: Provides geolocation features for location-based job searches.

You can read more about each integration in the [Integrations](./Integrations) section.

---

## Security and Authentication

To ensure a secure and seamless user experience, the platform uses **phone number-based authentication** with SMS verification. This approach guarantees that only legitimate users can access the platform. The platform also employs **JWT (JSON Web Tokens)** to manage sessions securely.

More details are available in the [Authentication](./Authentication) section.

---

## Architecture and Scalability

The platform is designed to handle a growing user base and increasing volumes of job listings without compromising performance. Features like horizontal scaling, load balancing, and optimized database queries ensure that the system remains fast and reliable as it scales. 

For more

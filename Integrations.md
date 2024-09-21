## 1. Telegram API Integration

**Overview**  
The platform integrates with the Telegram API to gather job postings from various channels and groups, making them accessible through a centralized system. Telegram API is also used to send real-time notifications to users about job matches.

**Key Technologies**  
1. **TDLib (Telegram Database Library)**: Used for efficient interaction with the Telegram API. It allows the platform to extract job-related messages from channels, groups, and chats.
2. **Telegram Bot API**: Used to deliver job alerts and notifications directly to users via Telegram, ensuring real-time updates.

**Examples of Use**  
- **TDLib** scrapes job postings from Telegram groups and channels, converting them into structured data that is stored in the platform’s **MySQL** database.
- **Telegram Bot API** is used to send personalized job recommendations and updates to users’ Telegram accounts, based on their preferences and location.
- The integration allows for the extraction of job posts in real time, enabling users to see the latest job opportunities without delay.

---

## 2. SMS Authentication Integration

**Overview**  
To secure user registration and login, the platform integrates with **Eskiz.uz** for SMS-based phone number verification. Users receive a one-time passcode (OTP) via SMS to authenticate their accounts, ensuring secure access.

**Key Technologies**  
1. **Eskiz.uz API**: Handles the sending of SMS messages with verification codes during user registration and login processes.

**Examples of Use**  
- When a user registers on the platform, an SMS containing a verification code is sent via the **Eskiz.uz API**, and the user enters the code to confirm their account.
- For secure login, users request an OTP, which is sent through **Eskiz.uz** and must be entered before accessing their account.
- This integration ensures secure and reliable user authentication, reducing the risk of unauthorized access.

---

## 3. Payment Gateway Integration

**Overview**  
The platform provides employers with the ability to pay for premium job postings or featured listings through integrated payment gateways. Payments are processed securely and efficiently using **Click** and **Payme**, popular payment systems in the region.

**Key Technologies**  
1. **Click**: A payment gateway for automating transactions related to job postings or featured listings.
2. **Payme**: Another payment gateway integrated into the platform for secure and fast payment processing.

**Examples of Use**  
- Employers can purchase premium job postings or promote their listings by using **Click** or **Payme**, with payments securely processed through the selected gateway.
- Payment transactions, such as fees for job promotions, are handled automatically via **Click** or **Payme**, ensuring seamless and secure transactions.
- The system tracks payments and updates job posting status (e.g., promoted listings) once the payment is successfully processed.

---

## 4. Geolocation Integration

**Overview**  
The platform integrates geolocation services to provide location-based job recommendations and notifications. Users can filter job listings based on proximity to their current location using the **Google Maps API**.

**Key Technologies**  
1. **Google Maps API**: Enables users to search for jobs near their current location and visualize job opportunities on a map.

**Examples of Use**  
- When users access the platform, the **Google Maps API** is used to determine their location, allowing the platform to suggest nearby job listings.
- Users can search for jobs within a certain radius, and the **Google Maps API** displays these jobs on a map, giving a clear visualization of their location relative to the user.
- Real-time notifications are sent to users when jobs become available within their specified geographic range.

---

## 5. Machine Learning and AI Integration

**Overview**  
The platform utilizes AI to classify and standardize job listings from various sources. By applying machine learning algorithms, the platform improves the quality and relevance of job listings, making it easier for users to find appropriate jobs.

**Key Technologies**  
1. **Python**: The primary programming language for AI and machine learning integration.
2. **Scikit-learn**: A Python library used for machine learning, including classification and clustering of job listings.
3. **Natural Language Processing (NLP)**: Used to analyze job descriptions and extract structured data such as job titles, locations, and salaries.

**Examples of Use**  
- **Python** scripts process and standardize raw job listings collected from Telegram and job boards, making the listings uniform across the platform.
- **Scikit-learn** models are trained to classify jobs based on categories (e.g., full-time, part-time, remote) and to detect duplicate listings.
- **NLP** techniques are applied to extract meaningful data from unstructured job descriptions, making it easier for users to search and filter jobs based on specific criteria.

---

[Next: Authentication](./Authentication)

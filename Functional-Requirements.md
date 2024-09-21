# Functional Requirements

## 1. Automated Job Listing Aggregation from Telegram and Job Websites

**Overview**  
The platform will automatically collect job listings from multiple sources, including Telegram channels, groups, and various job boards. This ensures that users have access to a centralized repository of job opportunities from across different platforms.

**Key Features**  
1. Integration with **TDLib** to interact with the Telegram API and extract job-related messages.
2. Use of **Node.js** with **Express** to manage job data collection, including scraping from external websites.
3. Conversion of job listings into a unified format for standardized presentation on the platform.
4. Regular, scheduled updates to fetch new listings, ensuring real-time access to the latest job postings.

**Examples**  
- The system automatically scrapes job listings from Telegram channels, formats them into a structured dataset, and stores them in the **MySQL** database for easy retrieval.
- New job listings from popular job websites are parsed in real-time and added to the platform’s centralized database.
- Users are presented with a seamless job search experience, where listings from Telegram and external job boards appear in a consistent, readable format.

---

## 2. Job Standardization Using AI

**Overview**  
To simplify job searches, the platform will leverage AI to standardize job postings into a unified format, removing inconsistencies and duplicates. This enables users to compare and evaluate different jobs easily.

**Key Features**  
1. Development of **Python**-based machine learning models to classify, normalize, and structure job listings.
2. Duplicate detection and removal of redundant listings, ensuring that users see only unique opportunities.
3. Multi-language support to handle job postings from international sources.

**Examples**  
- AI processes job listings and organizes them into standardized fields, such as job title, location, and salary, irrespective of the source format.
- Duplicate job listings from different channels or websites are automatically merged and shown as a single job opportunity.
- Multi-language AI processing allows the platform to normalize listings from global sources, ensuring users from different regions can easily navigate the listings.

---

## 3. Short-Term Job Search Functionality

**Overview**  
The platform will provide a dedicated feature for users seeking short-term job opportunities, enabling quick applications and fast confirmation for jobs lasting from 1 to 7 days.

**Key Features**  
1. Filters allowing users to search for short-term jobs based on duration, location, and job type.
2. Integration with location services to provide users with job listings near their current location.
3. Fast application and confirmation workflows, allowing users to apply for jobs and receive responses directly through the platform.

**Examples**  
- A user searches for a 3-day job within a 5km radius of their current location and receives a list of relevant short-term opportunities.
- An employer posts a short-term retail job, and users can apply and get confirmation directly through the platform within hours.
- The system sends real-time notifications about short-term job availability in specific geographic areas, based on the user’s location settings.

---

## 4. Smart Notifications

**Overview**  
The platform will provide users with smart notifications, ensuring they receive updates about job listings that match their preferences and location in real time.

**Key Features**  
1. Notifications sent via push alerts or Telegram based on user-defined job preferences and current location.
2. Configurable filters to customize notification triggers (e.g., job type, salary, location).
3. Instant alerts for high-priority job listings or newly posted short-term opportunities.

**Examples**  
- A user sets up a notification for jobs within 10km of their location, and the platform sends real-time alerts when new relevant jobs are posted.
- The system sends push notifications through Telegram when specific job categories, such as part-time or remote work, become available.
- Users can enable or disable specific notification types through their profile settings, customizing the experience to their needs.

---

## 5. User Profile and Dashboard

**Overview**  
Users will have a personalized profile and dashboard where they can manage their job search activities, qualifications, and preferences.

**Key Features**  
1. **Registration** via phone number and SMS for secure authentication.
2. A personal dashboard that allows users to manage job applications, saved jobs, and transaction history.
3. Endorsements from employers, allowing job seekers to validate their experience and build a positive reputation on the platform.

**Examples**  
- A user sets up a profile with qualifications, work experience, and preferences, and the system recommends jobs based on this data.
- In the dashboard, users can see a history of applied jobs, track the status of each application, and review feedback from employers.
- Users receive ratings from employers on completed projects, which boosts their credibility and ranking on the platform.

---

## 6. Employer Job Posting Interface

**Overview**  
Employers will have access to a dedicated interface that simplifies job posting and candidate management.

**Key Features**  
1. A job posting form where employers can easily input details like job title, salary, and location.
2. A system to manage candidate applications, allowing employers to filter, review, and communicate with job seekers.
3. Integration with payment systems to handle job posting fees or featured job placements.

**Examples**  
- Employers fill out a job posting form, specifying all necessary details, and the job is published on the platform within minutes.
- Employers can see a list of applicants, filter by qualifications, and initiate contact through the platform’s messaging system.
- The platform allows employers to pay for job posting upgrades, such as promoted listings, through an integrated payment system.

---

[Next: Non-Functional Requirements](./Non-Functional-Requirements)

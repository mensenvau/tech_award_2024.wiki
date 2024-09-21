# Functional Requirements

## 1. Automated Job Listing Aggregation from Telegram and Job Websites

**Overview**  
The platform will automatically collect job listings from various sources such as Telegram channels, groups, and external job boards.

**Key Features**  
1. Integration with **TDLib** to interact with the Telegram API and extract messages containing job listings.
2. Use of **Node.js** with **Express** to handle the job data collection and integrate with external websites for scraping job listings.
3. Normalize and format all collected job listings into a consistent format for display on the platform.

**Examples**  
- The system scrapes Telegram channels and automatically transforms job postings into a unified format, then stores them in a **MySQL** database.
- New job listings published on external job boards are parsed and added to the platform’s database in real-time.
- Users can browse both Telegram-based and website-based job listings in a single standardized interface.

---

[Next: Non-Functional Requirements](./Non-Functional-Requirements)

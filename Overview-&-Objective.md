## Overview

The platform combines secure data handling with a fast, coach-focused editing experience built around Firebase, Stitch, and N8N.

* The system provides:

- A custom real-time nutrition plan editor  
- Automated nutrition plan generation using client intake data  
- A master food database sourced from the USDA  
- Secure storage and real-time syncing through Firebase Firestore  
- A Stitch-based UI for the client and coach dashboards

---

## System Architecture

The platform uses a dual-hub architecture to separate marketing, client experience, and backend automation.

### Wix (Marketing Hub)
- Public-facing website  
- Branding and checkout  

### Stitch (Client & Coach UI)
- Client intake screens  
- Coach dashboards  
- Triggers N8N workflows via webhooks  

### N8N (Automation Engine)
- Flow A: Nutrition plan generation  
- Flow B: USDA food ingestion  
- Connects Stitch to Firebase  

### Firebase Firestore (Real-Time Database)
- Stores nutrition plans  
- Stores the Food Master List  
- Powers the live editing engine in the custom editor

---

## Key Findings

* Manual intake and nutrition planning consume significant time. The process currently takes 1–2.5 hours per client, limiting the number of clients the trainer can serve daily.
* Automating repetitive tasks can directly increase revenue. By offloading data entry and formula calculations to an automated system, the trainer can focus on higher-value services, potentially earning thousands more weekly.
* Data accuracy and reliability are critical to adoption. The client emphasized that automation must be trustworthy and align closely with human judgment; if accuracy is compromised, the system will not be used.
* Security and cost are the main barriers. Peak Fitness needs a solution that stores data securely and remains affordable. We are targeting under $200 per year instead of the quoted $150,000 per year from commercial AI systems.
* Scalability potential is high. The same framework can be adapted for other service-based industries such as education, wellness, and personal care. Any business that relies on client intake and personalized service generation.

---

## Recommendations

* Expand and maintain the custom food database to include additional foods, brands, and specialty diets.
* Integrate barcode scanning to automate nutrition data entry and reduce manual database updates.
* Develop automated goal recalculation to regenerate meal plans as client metrics change.
* Build a client-facing mobile application for nutrition access, progress tracking, and communication.
* Introduce AI-assisted features to support client interaction and reduce coach administrative workload while preserving rule-based accuracy.

---

## Project Milestones: E.g. Major steps required to complete your project.

* Milestone 1: Discovery & Requirements
* Milestone 2: N8N Infrastructure & Data Model
* Milestone 3: Intake Workflow & Rules Engine
* Milestone 4: Trainer Dashboard & Delivery 
* Milestone 5: Security, Testing & Final Demo

---

## Materials List:

Hardware
* Personal laptops/desktops for development and testing
* Internet connectivity for cloud-based services and API access
* Audio/video recording equipment for project demonstration and marketing video production

---

## Software

* n8n (Cloud Version) – Workflow automation platform used to implement all business logic and orchestration
* Firebase / Firestore – Cloud database used for structured data storage and retrieval
* Microsoft Excel – Data preprocessing, normalization, and validation of the food database
* GitHub – Version control, issue tracking, and project documentation
* Google Forms / Web-based Forms – Client intake data collection
* Google Video / Screen Recording Tools – Marketing and demonstration video production
* USDA FoodData Central – Open-source nutrition data reference used during database construction
* HTML/CSS/JavaScript – Front-end interface development and prototyping

---

## Conclusion

This project delivered a functional nutrition automation platform that replaces manual meal planning with a scalable, rule-based system designed for real coaching workflows. By combining clean data, automation logic, and human oversight, the platform improves accuracy, saves time, and enables sustainable growth for small fitness businesses. Most importantly, the project demonstrates how technical and organizational skills developed through academic study can be applied to solve real-world problems with lasting impact beyond graduation.



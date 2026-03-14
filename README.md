# Prefast Platform

[**Live Platform: prefast.es**](https://prefast.es)

## Technical Summary
Prefast is a production-grade SaaS platform designed for freelancers and SMEs to generate professional budgets and quotes. The platform is currently **active** and manages a database of **hundreds of registered users**, providing a streamlined workflow for financial document generation.

### ⚠️ Technical Audit & Security Notice
As a security-conscious engineer, I must acknowledge that this public repository serves as a technical showcase.
* **Privacy:** The core source code is kept in a private repository for commercial and intellectual property reasons.
* **Security Oversight:** I acknowledge the accidental exposure of configuration variables (.env) during early development phases. I have since implemented secret rotation and professional environment management to mitigate these risks in the production environment.
* **Legacy Practices:** This showcase highlights my transition from monolithic architectures (seen in previous DAM projects) to modern, scalable full-stack frameworks.

## Technical Stack
The platform is built on a modern, high-performance stack to ensure reliability for its active user base:

* **Frontend:** **Next.js (App Router)** utilizing **Tailwind CSS** for responsive design and **Framer Motion** for interactive UI components.
* **Backend & API:** **Next.js API Routes** handling business logic and document generation.
* **Authentication:** **NextAuth.js** integration supporting **Google OAuth 2.0** and secure credentials-based login.
* **Database & ORM:** **MySQL** managed through **Prisma ORM**, ensuring type-safety and efficient schema migrations.
* **Infrastructure:** Scalable deployment with SSL encryption and automated CI/CD pipelines.

## Key Features & Production Milestones
* **Automated Budgeting:** Real-time calculation of taxes, subtotals, and totals to eliminate manual errors.
* **Client Management:** Integrated CRM-lite features to store and reuse client data for rapid document creation.
* **PDF Engine:** High-fidelity PDF generation and instant download capabilities for professional delivery.
* **User Base:** Currently supporting a growing community of hundreds of active users with 99.9% uptime.

## Engineering Evolution
Prefast represents the practical application of my engineering background. [cite_start]While my earlier academic projects (like MasterBills) utilized Symfony and JavaFX[cite: 13, 14], Prefast demonstrates my proficiency in the **JavaScript/TypeScript ecosystem** and my ability to maintain a live, user-facing product in a competitive market.

---
*For technical inquiries or architecture discussions, please refer to the contact information on my main GitHub profile.*

# Final Year Project
## Multi-Tenant SaaS SMS Marketing Platform with AI Assistant

---

# Student Information

**Name:** Omar Belfeki  
**Phone:** 53354979  
**Email:** omarbelfeki1@gmil.com  

**University:** Faculty of Sciences of Sfax (FSS)  
**Supervisor (Encadreur):** Ahmed Ben Jemaa  
**Supervisor (Professional):** Majdi Abbes  
**Company :** Carthage Dev 

---

# 1. Project Context

The rapid digital transformation of businesses has increased the need for reliable, scalable, and intelligent communication platforms.  
Many companies still rely on manual or non-scalable SMS solutions that lack automation, reporting, AI optimization, and multi-tenant management.

This project proposes the design and development of a **Multi-Tenant SaaS SMS Marketing Platform** enhanced with an **AI-powered message assistant**.

The platform allows businesses to:

- Send bulk SMS campaigns
- Manage contacts and groups
- Track delivery reports (DLR)
- Manage virtual SMS credits
- Use AI to generate optimized marketing messages

---

# 2. Problem Statement

Traditional SMS systems suffer from:

- Lack of scalability
- No tenant isolation
- Manual message writing
- Weak reporting systems
- No automated billing integration
- No AI optimization
- No structured architecture

The challenge is to build a **secure, scalable, and multi-tenant SaaS platform** that addresses these limitations.

---

# 3. Project Objectives

## 3.1 Main Objective

To design and implement a scalable SaaS SMS platform with AI integration and multi-tenant architecture.

## 3.2 Specific Objectives

- Implement JWT-based authentication
- Design a multi-tenant system architecture
- Develop contact & group management modules
- Implement campaign scheduling and execution
- Integrate SMS provider API
- Implement delivery report tracking
- Develop a billing & payment integration module
- Add AI assistant for SMS generation
- Ensure security and audit logging
- Produce complete UML documentation

---

# 4. Proposed Solution

The proposed solution is a cloud-based SaaS platform composed of:

- API Gateway
- Authentication Service
- Campaign Management Module
- SMS Engine with Queue System
- AI Assistant Module
- Payment & Billing Module
- Reporting & DLR Module
- Multi-Tenant Database Architecture

The system uses:

- JWT authentication
- Role-based access control
- Redis queue for asynchronous processing
- External SMS Provider API
- Payment Gateway integration
- AI LLM integration for content generation

---

# 5. System Architecture Overview
<img width="1461" height="754" alt="fullDiagSequence" src="https://github.com/user-attachments/assets/3b1939f3-b756-4ec1-9516-ef1f844f47e4" />

---

# 6. UML Modeling

## 6.1 Use Case Diagram
<img width="371" height="827" alt="GLOBAL USE CASE DIAGRAM" src="https://github.com/user-attachments/assets/3420b176-34a4-470f-8a62-23252f311061" />

---
<img width="476" height="851" alt="ADMIN CLIENT (TENANT) USE CASE DIAGRAM" src="https://github.com/user-attachments/assets/9c1eb3f4-839c-4f43-9518-134963782af6" />
<img width="322" height="467" alt="OPERATOR USE CASE DIAGRAM" src="https://github.com/user-attachments/assets/e992c854-4332-48ac-8cb2-acea7a650bb3" />

---

## 6.2 Class Diagram

<img width="1301" height="1042" alt="diagramme de classes drawio" src="https://github.com/user-attachments/assets/3ef154c0-c010-45d1-bcf5-d7a6846cd02e" />

---

## 6.3 Sequence Diagrams

### Authentication Sequence

<img width="630" height="456" alt="Authentication (Login – JWT)" src="https://github.com/user-attachments/assets/c6112b0c-b8a1-4b10-a889-cec0ead401f0" />


### Campaign Creation Sequence

<img width="736" height="561" alt="Full Campaign Lifecycle" src="https://github.com/user-attachments/assets/6db0bc2c-1130-4667-a9a1-262cf4a2da2e" />

### SMS Engine Flow
<img width="512" height="323" alt="Delivery Report (DLR)" src="https://github.com/user-attachments/assets/b29e37b8-b0dd-4b32-a81f-daec2e0a7ffb" />

### Payment Flow

<img width="624" height="456" alt="Payment Flow (Konnect)" src="https://github.com/user-attachments/assets/dfdaa118-0169-415e-88b1-86a12beb8522" />


### AI Assistant Flow


<img width="759" height="355" alt="AI Assistant – Generate SMS" src="https://github.com/user-attachments/assets/8e956b63-e9f9-4331-8c98-44d4af3c6094" />

---

# 7. Technologies & Tools

- Backend: NestJS
- Frontend: Next.js
- Database: PostgreSQL
- Queue System: Redis/BullMq
- Authentication: JWT
- API Documentation: Swagger / OpenAPI
- AI Integration: Ollama or other
- Payment Gateway: Konnect

---

# 8. Security & Scalability

## Security Measures

- JWT authentication
- Role-based access control
- Password hashing
- Webhook signature verification
- API key encryption
- Tenant isolation
- Audit logging

## Scalability Measures

- Asynchronous queue processing
- Worker-based SMS sending
- Horizontal scaling capability
- Stateless API design

---

# 9. Expected Results

The final system will:

- Allow multiple companies to use the same platform securely
- Support bulk SMS campaigns
- Provide real-time delivery reports
- Integrate secure payment for credit recharge
- Use AI to optimize SMS content
- Offer complete API documentation
- Be fully modeled with UML diagrams

---

# 10. Innovation Aspect

The innovative aspect of this project lies in:

- AI-powered SMS generation
- Multi-tenant SaaS billing system
- Asynchronous SMS engine
- Enterprise-level architectural design
- Complete UML engineering documentation

---

# Signature

Omar Belfeki  
Phone: 53354979  
Email: omarbelfeki1@gmil.com

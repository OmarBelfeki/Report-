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

<img width="2960" height="1752" alt="Full Campaign Lifecycle" src="https://github.com/user-attachments/assets/ef4e9633-03f5-4e30-a837-23e31d6b4837" />


---

# 6. UML Modeling

## 6.1 Use Case Diagram

<img width="560" height="1063" alt="allUseCase" src="https://github.com/user-attachments/assets/9c30605c-cdfc-410a-9ab9-44e7e23a770a" />

---

<img width="508" height="1063" alt="adminClient" src="https://github.com/user-attachments/assets/cd293135-08ee-4364-82ee-660532c257a0" />

---

<img width="500" height="613" alt="operator" src="https://github.com/user-attachments/assets/51886819-41c6-4d6f-9aad-22a4b07a3e40" />


---

## 6.2 Class Diagram

<img width="1301" height="1042" alt="diagramme de classes drawio" src="https://github.com/user-attachments/assets/3ef154c0-c010-45d1-bcf5-d7a6846cd02e" />

---

## 6.3 Sequence Diagrams

### Authentication Sequence

<img width="2172" height="1374" alt="auth" src="https://github.com/user-attachments/assets/605cc2ac-6ad5-41af-81e2-02f69b623150" />

### Campaign Creation Sequence
<img width="2960" height="1752" alt="Full Campaign Lifecycle" src="https://github.com/user-attachments/assets/e40d0016-7bfd-41d6-9641-373ae8e321f8" />


### SMS Engine Flow
<img width="1580" height="942" alt="dlr" src="https://github.com/user-attachments/assets/ea4dba0b-3235-4ba0-8d35-c27732f4e51a" />

### Payment Flow
<img width="2292" height="1374" alt="payment (2)" src="https://github.com/user-attachments/assets/ba0db3c0-3213-4ac3-919c-1b5f2e972769" />


### AI Assistant Flow

<img width="2189" height="990" alt="AI Assitant" src="https://github.com/user-attachments/assets/dd00fa67-be55-49a5-bab8-413879fb6936" />


---

# 7. Technologies & Tools

- Backend: NestJS
- Frontend: Next.js
- Database: PostgreSQL
- Queue System: Redis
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

# **Tena v1.0.0 - Patient Data Management System**

<h1 align="center">Revolutionizing Healthcare Data Management</h1>

###

<div align="center">
  <img src="https://skillicons.dev/icons?i=html" height="60" alt="typescript logo"  />
  <img width="12" />
  <img src="https://skillicons.dev/icons?i=css" height="60" alt="typescript logo"  />
  <img width="12" />
  <img src="https://skillicons.dev/icons?i=js" height="60" alt="typescript logo"  />
  <img width="12" />
  <img src="https://skillicons.dev/icons?i=flask" height="60" alt="nextjs logo"  />
  <img width="12" />
  <img src="https://skillicons.dev/icons?i=python" height="60" alt="python logo"  />
  <img width="12" />
  <img src="https://skillicons.dev/icons?i=sqlite" height="60" alt="sqlite logo"  />
</div>

###

<div align="center">
  <img src="https://img.shields.io/badge/Version-v1.0.0-blue?style=for-the-badge&logo=github" height="25" alt="version" />
  <img src="https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge" height="25" alt="status" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" height="25" alt="license" />
  <img src="https://img.shields.io/badge/Healthcare-Digital%20Transformation-purple?style=for-the-badge" height="25" alt="healthcare" />
</div>

###

## **Project Overview**

**Tena v1.0.0** is a web-based healthcare platform designed to digitize patient information and improve data management in small clinics and health centers. The system provides a centralized, role-based environment where patient records can be securely stored, accessed, and updated by authorized medical staff.

### **Target Sector**
- Health sector clinics
- Health centers
- Community-based medical facilities

### **Core Focus**
- Digital patient registration
- Secure medical data storage
- Role-based access control
- Improved department coordination

## **Problem Statement**

### **General Problem**
Many healthcare facilities still rely on manual, paper-based systems for managing patient data, leading to:
- Inefficiencies and data loss
- Delayed medical services
- Difficulty accessing patient history

### **Specific Problems**
-  **Paper-Based Records**: Easily lost, damaged, or duplicated
-  **Limited Data Access**: No instant access across departments
-  **Inefficient Referrals**: Manual paper-based processes cause delays
-  **Poor Organization**: Scattered medical histories
-  **Lack of Patient Visibility**: No digital access to own records

##  **System Architecture**

### **Role-Based Workflow**
```mermaid
graph LR
    A[Public Website] --> B[Login Portal]
    B --> C[Admin Dashboard]
    B --> D[Doctor Dashboard]
    B --> E[Registrar Dashboard]
    B --> F[Laboratory Dashboard]
    B --> G[Patient Dashboard]
    
    C --> H[(SQLite Database)]
    D --> H
    E --> H
    F --> H
    G --> H
```


##  **Key Features**

### **For Admins**
-  System configuration and user management
- Analytics and reporting
-  Role and permission assignment

### **For Doctors**
-  Patient medical record access
- Diagnosis and treatment documentation
-  Laboratory test referrals
-  Appointment scheduling

### **For Registrars**
- New patient registration
- Patient search and updates
- Digital record management

### **For Laboratory Staff**
-  View referred patients
-  Enter test results
-  Generate lab reports

### **For Patients**
-  View medical history (read-only)
-  Check appointments
-  Access test results
- Update contact information

##  **Tech Stack**

### **Frontend**
```
HTML
CSS
JavaScript

```

### **Backend**
```python
Flask 
SQLite Database
```

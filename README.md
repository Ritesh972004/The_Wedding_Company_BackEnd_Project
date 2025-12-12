# 🚀 Organization Management Service – Backend API  
A complete **Multi-Tenant Organization Management System** built using **FastAPI** and **MongoDB**, designed for clean architecture, modular structure, and professional API documentation.

This backend allows multiple organizations to register, each with its own admin user and dedicated database collection. The project also features a **custom-built white-themed Swagger UI** for demonstration.

---

## 📸 Project UI Screenshot  

> *(Place your screenshot in the project directory as `screenshot.png`)*  
![Swagger UI Screenshot](./a.png)

---

# 🧾 Table of Contents

1. Overview  
2. Features  
3. Tech Stack  
4. System Architecture  
5. MongoDB Multi-Tenant Structure  
6. Project Structure  
7. Installation Steps  
8. Environment Setup  
9. Running the Server  
10. API Documentation  
11. Authentication Workflow  
12. Error Handling  
13. Testing the APIs  
14. Future Improvements  
15. Author  

---

# 📝 **1. Overview**

The Organization Management Service provides a backend solution to:

- Create and manage organizations  
- Register and authenticate admin users  
- Update or delete organization profiles  
- Serve secure and clean API documentation  
- Handle multi-organization data separation  

This system is ideal for:

- College projects  
- Internship/backend assignments  
- Scalable SaaS platforms needing multi-tenancy  
- Admin dashboards  
- Learning FastAPI + MongoDB architecture  

---

# ⭐ **2. Key Features**

### 🟢 Organization Features
- Register new organizations  
- Auto-create admin accounts  
- Update and delete organizations  
- Separate database collections for each organization  

### 🔐 Admin Authentication
- Login using email/password  
- JWT token-based authentication  
- Role-based access control structure ready  

### 🎨 Custom Swagger UI
- Clean white theme  
- Badges removed  
- Enhanced UI styling  
- User-friendly for evaluators  

### ⚙ System Enhancements
- Modular folder structure  
- Database abstraction layer  
- Strong data validation using Pydantic  
- Security implemented using modern hashing and JWT  

---

# 🏛️ **3. Tech Stack**

| Component | Technology Used |
|----------|------------------|
| Backend Framework | **FastAPI** |
| Database | **MongoDB (Local/Atlas)** |
| Language | **Python 3.8+** |
| Authentication | **JWT + Passlib Hashing** |
| API Server | **Uvicorn** |
| Schema Validation | **Pydantic** |

---

# 🧱 **4. System Architecture Overview**


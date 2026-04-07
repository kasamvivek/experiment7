# 🔐 Experiment 7: Role-Based Authorization using Spring Boot

---

## 📌 Objective

To implement Role-Based Access Control (RBAC) using Spring Boot and Spring Security, ensuring that API endpoints are accessible only to users with appropriate roles.

---

## 🛠️ Technologies Used

* Java
* Spring Boot
* Spring Security
* Maven
* Postman

---

## 📁 Project Structure

```
src/
 ├── main/
 │   ├── java/com/example/experiment7/
 │   │   ├── config/
 │   │   │   └── SecurityConfig.java
 │   │   ├── controller/
 │   │   │   ├── PublicController.java
 │   │   │   ├── UserController.java
 │   │   │   └── AdminController.java
 │   │   └── Experiment7Application.java
 │   └── resources/
 │       └── application.properties
 ├── screenshots/
 └── pom.xml
```

---

## 🔐 Roles Defined

* ROLE_USER
* ROLE_ADMIN

---

## 👤 Users for Testing

| Username | Password | Role  |
| -------- | -------- | ----- |
| user1    | user123  | USER  |
| admin1   | admin123 | ADMIN |

---

## 🌐 API Endpoints

### 1. Public Endpoint

* **GET** `/api/public/hello`
* Access: Public
* Response:

```
This is a public endpoint
```

---

### 2. User Endpoint

* **GET** `/api/user/profile`
* Access: USER, ADMIN
* Response:

```
Welcome, authenticated user
```

---

### 3. Admin Endpoint

* **GET** `/api/admin/dashboard`
* Access: ADMIN only
* Response:

```
Welcome, admin
```

---

## 🔐 Security Configuration

* Public endpoints are accessible without authentication
* USER endpoints require USER or ADMIN role
* ADMIN endpoints require ADMIN role
* HTTP Basic Authentication is used
* Form login is disabled

---

## 🧪 Postman Testing

### ✅ Case 1: Public Access

* No authentication required
* Result: **200 OK**

### ✅ Case 2: USER Access

* Login as `user1`
* Access `/api/user/profile`
* Result: **200 OK**

### ❌ Case 3: USER Accessing Admin Endpoint

* Login as `user1`
* Access `/api/admin/dashboard`
* Result: **403 Forbidden**

### ✅ Case 4: ADMIN Access

* Login as `admin1`
* Access `/api/admin/dashboard`
* Result: **200 OK**

### ❌ Case 5: Invalid Login

* Wrong credentials
* Result: **401 Unauthorized**

### ❌ Case 6: No Authentication

* No credentials provided
* Result: **401 Unauthorized**

---

## 📸 Screenshots

### 1. Public Endpoint

![Public](screenshots/01-public-endpoint.png)

### 2. USER Access Success

![User](screenshots/02-user-success.png)

### 3. USER Forbidden Access

![Forbidden](screenshots/03-user-forbidden.png)

### 4. ADMIN Access Success

![Admin](screenshots/04-admin-success.png)

### 5. Invalid Login

![Invalid](screenshots/05-invalid-login.png)

### 6. No Authentication

![NoAuth](screenshots/06-no-auth.png)

---

## ✅ Result

The role-based authorization system was successfully implemented. The application correctly authenticated users and restricted access to API endpoints based on assigned roles.

---

## 🎯 Conclusion

Role-Based Access Control (RBAC) was successfully implemented using Spring Security. The system ensured secure access by allowing only authorized users to access specific endpoints and properly handled unauthorized and forbidden requests.

---

## 📚 Learning Outcomes

* Learned the concept of authentication and authorization
* Implemented role-based access control in Spring Boot
* Secured REST APIs using Spring Security
* Tested API endpoints using Postman

# OAuth 2.0 Overview

OAuth 2.0 (Open Authorization) is a standard that allows a website or application to access resources hosted by other web apps on behalf of a user. It provides consented access and restricts actions a client app can perform on behalf of the user without sharing user credentials.

### Key Points
- OAuth 2.0 is **not** an authentication protocol but an **authorization protocol**.
- Access Tokens do not have a specific format, but JSON Web Token (JWT) is commonly used.
- Access Tokens may have an **expiration date** for security reasons.
- Instead of directly returning an Access Token, the **Authorization Code Flow** enhances security by using a short-lived Authorization Code that is exchanged for an Access Token.

## OAuth 2.0 Authorization Code Flow

### **Step-by-Step Flow**

1️⃣ **Browser → Authorization Server (Google)**  
   The browser (frontend) redirects the user to the Google authentication server.

2️⃣ **Authorization Server → Browser (Auth Code)**  
   After login, Google sends back an **Authorization Code** to the browser.

3️⃣ **Browser → Client Backend App**  
   The browser sends the **Authorization Code** to the backend of the 3rd Party App (along with Client ID, but **not** Client Secret).

4️⃣ **Client Backend App → Authorization Server (Auth Code + Client ID + Client Secret)**  
   The backend securely exchanges the **Authorization Code** for an **Access Token** (and ID Token if requested).

5️⃣ **Authorization Server → Client Backend App (Access Token)**  
   The backend receives the **Access Token**.

6️⃣ **Client Backend App → Google APIs (Using Access Token)**  
   The backend uses the **Access Token** to retrieve user details (e.g., email, name, etc.).

---

### **🔒 Security Best Practices**
✅ **Client Secret is only used in the backend (never in the browser).**  
✅ **Access Token is never sent to the browser (only used by the backend).**  
✅ **ID Token (if included) contains user identity details.**  

By following this flow, applications can securely authenticate users via OAuth 2.0 without exposing sensitive credentials. 🚀


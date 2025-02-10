# Operational Stories

## Overview  
This page outlines the primary use cases for **LAG-Missionplanning**, describing how different users interact with the system to achieve their goals.

---

## Use Case 1: User Registration  

**Description:**  
A new user signs up for an account to access the system.

**Actors:**  
- User  
- System  

**Preconditions:**  
- User must have a valid email address.  
- User must agree to terms and conditions.  

**Main Flow:**  
1. The user navigates to the registration page.  
2. The user enters their details (name, email, password).  
3. The system validates the input.  
4. If valid, the system creates an account and sends a confirmation email.  
5. The user confirms the email.  

**Alternate Flow:**  
- If the email is already in use, an error message is displayed.  
- If the password does not meet security requirements, the system prompts for a stronger password.  

**Postconditions:**  
- The user has an active account and can log in.  

---

## Use Case 2: Password Reset  

**Description:**  
A user resets their password when they forget it.

**Actors:**  
- User  
- System  

**Preconditions:**  
- The user must have a registered email.  

**Main Flow:**  
1. The user clicks "Forgot Password" on the login page.  
2. The system asks for the registered email.  
3. The system sends a password reset link.  
4. The user clicks the link and enters a new password.  
5. The system updates the password and confirms the change.  

**Alternate Flow:**  
- If the email is not found, an error message is displayed.  

**Postconditions:**  
- The user can log in with the new password.  

---

## Additional Use Cases  

- **Use Case 3: Creating a New Project**  
- **Use Case 4: Managing User Permissions**  
- **Use Case 5: Exporting Reports**  

---

### Notes  
- This document is a work in progress. Feel free to contribute by editing this page!  
- For technical implementation, refer to our [API documentation](../API-Docs).  

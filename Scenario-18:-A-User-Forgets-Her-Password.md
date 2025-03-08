## **Page title**
Scenario 18

## **Scenario Title**  
User Forgot Password

## **Related Picture**  
<img src="https://github.com/user-attachments/assets/c19b1dd0-9e2c-45d4-bc6f-568169a6664c" alt="DALL·E 2025-03-08 14 49 03 - A cartoon-style illustration of an elderly woman sitting at a desk, looking anxious and frustrated as she stares at a computer screen. She is wearing" width="500">

## **Use Case**  
An elderly user who has forgotten her password clicks the "Forgot My Password" button to initiate a reset process.

## **Precondition**  
- User is registered and has an active account.  
- User's registered email is verified and accessible.

## **Flow of events**  
1. **User Action:** The elderly user clicks on the "Forgot My Password" button on the login page.  
2. **System Response:** The system displays a form prompting the user to enter her registered email address.  
3. **User Action:** The user enters her registered email address and submits the form.  
4. **System Response:** The system sends a verification email to the provided address with a password reset link.  
5. **User Action:** The user opens her email, clicks the password reset link, and is redirected to a secure password reset page.  
6. **User Action:** On the reset page, the user enters a new password that meets the security requirements.  
7. **System Response:** The system validates the new password, updates it in the database, and confirms the successful password reset.  
8. **User Action:** The user logs in with her new password.

## **System Response**  
- Displays clear instructions and confirmation messages at each step.  
- Sends a verification email immediately after the email submission.  
- Validates the new password against security standards (minimum 8 characters, includes uppercase, lowercase, and a number).  
- Updates the user's account with the new password and provides a confirmation message upon successful update.

## **Requirements Covered**  
- **1.1.1 User Registration & Login**  
  - *1.1.1.1 Registration Requirements*  
    - 1.1.1.1.1 Users shall be able to register using a unique username, a valid email address, and a secure password.  
    - 1.1.1.1.2 User passwords shall comply with security standards, including a minimum length of 8 characters, including at least one uppercase letter, one lowercase letter, and one number.  
    - 1.1.1.1.3 Users shall accept the Terms of Use and Privacy Policy to complete registration.  

  - *1.1.1.2 Login Requirements*  
    - 1.1.1.2.1 Registered users shall log in using their registered credentials.  
    - 1.1.1.2.2 Registered users shall be able to securely log out from the system.

- **1.1.2 Profile Management**  
  - *1.1.2.1 Account Management Requirements*  
    - 1.1.2.1.5 Registered users should be able to change their username and password.  
    - 1.1.2.1.13 Users shall be able to reset their password via email.

- **1.1.3 User Types and Permissions**  
  - *1.1.3.1 Non Registered User Permissions*  
    - 1.1.3.1.3 Non-registered users shall be able to use forget password functionality.

- **Non-Functional Requirements – Security and Privacy**  
  - 2.2.1 Passwords shall be stored securely using hashing.  
  - 2.2.3 Access to user information shall be protected by a secure authentication method (e.g., multi-factor authentication).

## **Mockups**  
![WhatsApp Image 2025-03-08 at 15 15 05](https://github.com/user-attachments/assets/d169f13d-9102-4b17-a600-9a0c2c10ebc3)
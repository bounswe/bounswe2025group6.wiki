<img src="https://github.com/user-attachments/assets/5ad60283-0bc4-4ecb-8719-4c31076315b2" width="500" height="500" />

## **Scenario Title**  
- User Registration

## **User Profile**  
- Ahmet is a 32-year-old marketing executive from Istanbul who struggles to maintain a healthy lifestyle due to his demanding career. He’s passionate about fitness and wants to improve his nutrition to match his goals, such as muscle gain and energy enhancement. Ahmet seeks an easy-to-use platform to help plan meals and track his diet.

## **Use Case**  
- Ahmet needs to register to access personalized meal plans, recipes, and nutrition tracking features tailored to his fitness goals.

## **Precondition**  
- Ahmet is not yet registered on the platform.  
- The user type toggle is set to “Personal User” which needs to be confirmed before proceeding.

## **Flow of Events**  
1. Ahmet visits the platform's homepage and ensures the user type toggle is set to “Personal User” (default).  
2. He clicks on the “Join Now” button to begin registration.  
3. Ahmet enters his username, email address, creates a password.  
4. He accepts the Terms of Use and Privacy Policy and clicks “Create Account.”  
5. The system checks for any errors (e.g., invalid email, password requirements) and confirms the account creation.  
6. If successful, Ahmet is redirected to his dashboard. If there are errors, appropriate messages prompt him to correct them.

## **System Response**  
- **Successful Registration**: Ahmet is shown a confirmation message like “Account successfully created! Welcome, Ahmet!” and redirected to the dashboard where he can begin meal planning, tracking nutrition, and exploring recipes.  
- **Failed Registration**: If there are errors (e.g., invalid email or weak password), the system displays an error message prompting Ahmet to fix the issue (e.g., “Invalid email format” or “Password must be at least 8 characters with one uppercase letter, one lowercase letter, and one number”).

## **Requirements Covered**
- **1.1.1: Registration & Login**  
  - **1.1.1.1.1** Users shall be able to register using a unique username, a valid email address, and a secure password.  
  - **1.1.1.1.2** User passwords shall comply with security standards, including a minimum length of 8 characters, including at least one uppercase letter, one lowercase letter, and one number.  
  - **1.1.1.1.3** Users shall accept the Terms of Use and Privacy Policy to complete registration.  
- **1.1.3: User Types and Permissions** 
  - **1.1.3.1.1.1** Users shall be able to see Terms of Use and Privacy Policy.
  - **1.1.3.1.2.1** Users shall be able to register as a specific user type, including "Personal User".

## **Mockups**  
![Updated mock up](https://github.com/user-attachments/assets/a4de0049-61a4-47e9-af7a-7d97c513addd)

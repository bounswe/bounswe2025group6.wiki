<img src="https://github.com/user-attachments/assets/9e440c75-8036-417c-addb-79491bca683f" width="500" height="500" />

## **Scenario Title**  
- Market Registration

## **User Profile**  
- Ahmet is a 35 year old manager at a local grocery store in Ankara. His goal is to expand his business by offering better services through an online platform. He wants to share market information, products, and promotions with potential customers, while also tracking the sales of specific items.

## **Use Case**  
- Ahmet needs to register as a **Market** on the platform to manage his store’s listings, update product availability, and promote his grocery market to platform users.

## **Precondition**  
- Ahmet has a registered grocery market with official certification.
- The user type toggle is set to “Market” which needs to be confirmed before proceeding.

## **Flow of Events**  
1. Ahmet navigates to the platform’s registration page.  
2. He checks the user type toggle and ensures it is set to “Market”  
3. Ahmet enters his store's details, including the market name, email address, and a secure password.  
4. He uploads the official certification number proving that his store is registered as a legitimate market.  
5. Ahmet accepts the Terms of Use, Privacy Policy, and confirms his role as a Market User.  
6. He submits the registration form.  

## **System Response**  
- **Successful Registration**:  
  - The system verifies the submitted credentials and the document. If valid, Ahmet receives a confirmation message: "Registration Successful! Welcome, Ahmet!"  
  - He is redirected to his Market User dashboard, where he can start managing his market’s product listings, stock, and promotions.  
- **Failed Registration**:  
  - If any field is missing or incomplete, the system will display an error message: "Please fill in all required fields."  
  - If the uploaded document number cannot be verified, the system will show: "Document verification failed. Please upload a valid market registration document number."  

## **Requirements Covered**
- **1.1.1: Registration & Login**  
  - **1.1.1.1.1** Users shall be able to register using a unique username, a valid email address, and a secure password.  
  - **1.1.1.1.2** User passwords shall comply with security standards, including a minimum length of 8 characters, including at least one uppercase letter, one lowercase letter, and one number.  
  - **1.1.1.1.3** Users shall accept the Terms of Use and Privacy Policy to complete registration.  

- **1.1.3: User Types and Permissions**  
  - 1.1.3.1.1.1 Users shall be able to see Terms of Use and Privacy Policy.
  - 1.1.3.1.4.1 Users shall be able to register as a specific user type, including "Market".
  - 1.1.3.1.4.2 Users shall be able to provide additional credentials relevant to their selected user type (e.g., market's license number).

- **1.2.1: Budget Grocery Search & Comparison**  
  - **1.2.1.1** The system shall allow users to search for grocery products across multiple retailers by category, name, or price.  
  - **1.2.1.2** The system shall allow users to compare the prices of grocery products among retailers.  
  - **1.2.1.3** The system shall update real-time stock availability for each product.  
  - **1.2.1.4** The system shall display real-time pricing data for each product.  

- **1.2.3: Community Recipe Sharing**  
  - **1.2.3.2** The system shall allow users to share grocery-related information, including products and promotions, with platform users.  
  - **1.2.3.5** The system shall display detailed ingredient lists for each meal recipe, including quantities (e.g., grams, liters), allergen information, and market-specific prices.  

## **Mockups**  
![Image Not Implemented](https://github.com/user-attachments/assets/eaa333a5-ff72-41e8-937e-c7f6a630ce68)  

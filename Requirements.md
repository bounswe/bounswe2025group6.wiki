
# **Glossary**

-   **Meal Planner:** A system feature that helps users organize their meals for a specific period, such as a day, a week, or a custom timeframe, by selecting and scheduling recipes.
-   **Allergen Information:** A detailed list of potential allergens present in ingredients and recipes, helping users with dietary restrictions avoid harmful substances.
-   **Budget Grocery:** A category of groceries that are affordable and cost-effective, offering budget-friendly ingredient options for meals.
- **Large Grocery Markets:** Big supermarket chains that offer a wide range of food products and ingredients.
- **Local Markets:** Independent grocery stores that are smaller in size compared to supermarket chains.
- **Local Markets:** Independent grocery stores that are smaller in size compared to supermarket chains.
- **Shopping List:** A list generated for a selected meal, detailing the necessary ingredients.  
- **Non-Registered User:** A guest user who can access limited features of the platform without signing up.  
- **Log In:** An action that allows users to pass the security phase and interact with the platform.  
- **Registered User:** A signed-up member with access to personalized features like saving recipes and creating meal plans.  
- **Dietitians:** Nutrition experts who provide guidance on healthy eating and verify nutrition-related content.  
- **Username:** A unique identifier chosen by the user to access the system.  
- **Secure Password:** A password with a minimum of 8 characters, including at least one uppercase letter, one lowercase letter, and one number.  
- **Valid Email Address:** A real, working email address required for account registration and communication.  
- **Terms of Use and Privacy Policy:** Legal agreements outlining the platform’s rules, data handling policies, and user rights, which must be accepted before using the service.  
- **Profile Page:** A section where registered users can view and modify their personal details and settings.  
- **Ingredient Lists:** A list of ingredients required for a specific recipe.
- **Comment:** A textual response to a recipe, market or meal added by registered users.
- **Q&A Page:** A community-driven platform within the system where users can post nutrition-related questions and receive answers from verified dietitians.
-   **Standard User:** A general user with basic access to the platform, such as viewing content, saving recipes, and tracking meals.
-   **Home Cook:** A user who prepares meals at home and may contribute recipes to the platform. Can also use meal planning tools and interact with other users.
-   **Admin:** A user with the highest level of access, responsible for managing users, content, permissions, and overall platform settings.
-   **Account:** A user profile that stores personal information, preferences, and access permissions based on the assigned role.
-   **Recipe:** A structured set of instructions for preparing a dish, including ingredients, quantities, and cooking steps.
-   **Meal Plan:** A scheduled selection of meals over a specific period, designed for dietary goals, convenience, or budgeting. May be created by users or dietitians.


# **1. Functional Requirements**

## **1.1 User Requirements**

### **1.1.1 User Registration & Login**

 - #### **1.1.1.1 Registration Requirements**

   - 1.1.1.1.1 Users shall be able to register using a unique username, a valid email address, and a secure password.  
   - 1.1.1.1.2 User passwords shall comply with security standards, including a minimum length of 8 characters, including at least one uppercase letter, one lowercase letter, and one number.  
   - 1.1.1.1.3 Users shall accept the Terms of Use and Privacy Policy to complete registration.  

 - #### **1.1.1.2 Login Requirements**

   - 1.1.1.2.1 Registered users shall log in using their registered credentials.
   - 1.1.1.2.2 Registered users shall be able to securely log out from the system.  

----------

### **1.1.2 Profile Management**
   - #### **1.1.2.1 Account Management Requirements**
     - 1.1.2.1.1 Registered users shall have a profile page.  
     - 1.1.2.1.2 Registered users shall be able to view and edit their profile information.  
     - 1.1.2.1.3 Registered users shall be able to set dietary preferences for personalized recommendations.  
     - 1.1.2.1.4 Registered users shall be able to upload, update, and remove their profile photo.  
     - 1.1.2.1.5 Registered users should be able to change their username and password.  
     - 1.1.2.1.6 Registered users shall be able to update their email address.
     - 1.1.2.1.7 Registered users shall be able to manage their notification preferences.
     - 1.1.2.1.8 Registered users shall have the option to set their profile visibility to public or private.
     - 1.1.2.1.9 Registered users should have the option to display achievements or badges on their profile.
     - 1.1.2.1.10 Registered users shall be able to permanently delete their account through account settings.
     - 1.1.2.1.11 Registered users shall see a confirmation step before permanently deleting their account to prevent accidental deletion.
     - 1.1.2.1.12 Registered users shall be required to enter their password to verify their identity before account deletion.
     - 1.1.2.1.13 The system shall display a warning message about the irreversible consequences of deleting the account.
     - 1.1.2.1.14 The system shall process the account deletion and remove all personal data upon successful deletion.
     - 1.1.2.1.15 The system shall display a confirmation message once the account is successfully deleted.
     - 1.1.2.1.16 If the account deletion fails, the system shall display an error message and provide an option to retry or contact support.
	 - 1.1.2.1.17 Users shall be able to reset their password via email if they forget their current password.
----------

### **1.1.3 User Types and Permissions**

 - #### **1.1.3.1 Non Registered User Permissions**
   - 1.1.3.1.1 Non-registered users shall be able to register.
   - 1.1.3.1.2 Non-registered users shall be able to see Terms of Use and Privacy Policy.
   - 1.1.3.1.3 Non-registered users shall be able to browse a limited selection of recipes, nutrition tips, and the local resource directory.

 - #### **1.1.3.2 Registered User Permissions**
   - 1.1.3.2.1.1 Shall have all non-registered user permissions.
   - 1.1.3.2.1.2 Registered users shall be able to browse recipes, nutrition tips, and the local resource directory.
   - 1.1.3.2.1.3 Registered users shall be able to comment, rate, or upload content. 
   - 1.1.3.2.1.4 Registered users shall have the option to delete their account via their profile settings.
   - 1.1.3.2.1.5 Registered users shall be able to follow other registered users.
   - 1.1.3.2.1.6 Registered users shall be able to view the meal plans of the users they follow, based on the visibility settings set by the followed user.
   - 1.1.3.2.1.7 Registered users shall  be able to participate in community discussions.
   - 1.1.3.2.1.8 Registered users shall  be able to create, edit, and delete personal meal plans.
   - 1.1.3.2.1.9 Registered users shall  be able to create, edit, and delete recipes with cost breakdowns.    
   - 1.1.3.2.1.10 Registered users shall  be able to bookmark recipes and meal plans.  
   - 1.1.3.2.1.11 Registered users shall  be able to comment on and like recipes.
   - 1.1.3.2.1.12 Registered users shall  be able to delete their comments on recipes and retract their likes from recipes.	   
   - 1.1.3.2.1.13 Registered users shall  be able to rate recipes based on taste and difficulty.  
   - 1.1.3.2.1.14 Registered users shall  be able to access nutrition tips based on dietary preferences.
   - 1.1.3.2.1.15 Registered users shall  gain the role of home cook if they provide 5 recipes that are approved by a dietitian user.
   - 1.1.3.2.16 Registered users shall  be able to ask questions on the Q&A page.

   - #### **1.1.3.2.1 Registered User Roles**

     - #### **1.1.3.2.1.1 Dietitian**
       - 1.1.3.2.1.1.1 Shall have all registered user permissions.
	   - 1.1.3.2.1.1.2 Shall upload a verification document for validation of their account. 
       - 1.1.3.2.1.1.3 Shall be able to provide verified nutrition advice.
       - 1.1.3.2.1.1.4 Shall have access to a professional dietitian dashboard for managing clients.
       - 1.1.3.2.1.1.5 Shall be able to create, edit, and delete meal plans.
	   - 1.1.3.2.1.1.6 Shall be able to rate recipes in terms of health.
	   - 1.1.3.2.1.1.7 Shall have a personal profile page within the system to display their professional information (name, university/college where they obtained their degree(s), areas of expertise, phone number, email, clinic location, and website link.)
       - 1.1.3.2.1.1.8 Shall be able to answer questions on the Q&A page.

     - #### **1.1.3.2.1.2 Home Cook**
       - 1.1.3.2.1.2.1 Shall have all registered user permissions.
       - 1.1.3.2.1.2.2 Shall be able to submit recipes for featured recognition.
       - 1.1.3.2.1.2.3 Shall be able to provide cooking tips and reviews.
       - 1.1.3.2.1.2.4 Shall be able to create, edit, and delete meal plans.
       - 1.1.3.2.1.2.5 Shall have an experience field to indicate cooking expertise level.
	   - 1.1.3.2.1.2.6 Shall gain the title of experienced cook if their recipes has average rating above 4 out of 5 and they have uploaded more than 20 recipes. 

 - #### **1.1.3.3 Admin Permissions**
   - 1.1.3.3.1 Shall have all have all registered user permissions.
   - 1.1.3.3.2 Shall be able to manage user accounts, including removing or banning accounts when necessary.  
   - 1.1.3.3.3 Shall be able to approve, edit, or remove user-generated content.  
   - 1.1.3.3.4 Shall be able to update local resource listings (food banks, farmers' markets).  
   - 1.1.3.3.5 Shall be able to manage reported content and user issues.


----------
# 1.2 System Requirements

## 1.2.1 Budget Grocery Search & Comparison
- **1.2.1.1:** The system shall allow users to search for grocery products across multiple retailers by category, name or price.
- **1.2.1.2:** The system shall allow users to compare the prices of grocery products among retailers.
- **1.2.1.3:** The system shall update & display up-to-date stock availability for each product.
- **1.2.1.5:** The system shall update & display up-to-date pricing data for each product.
- **1.2.1.6:** The system shall allow users to filter search results based on dietary restrictions, special preferences, and budget limits.
- **1.2.3.7:** The system shall maintain a searchable directory of local food banks, farmers' markets.

## 1.2.2 Nutrition Education
- **1.2.2.1:** The system shall provide a dedicated Q&A page where users can post questions related to healthy eating and nutrition.
- **1.2.2.2:** The system shall restrict responses to user questions on the Q&A page to verified dietitians only, with their answers highlighted or prioritized.
- **1.2.2.3:** The system shall allow verified dietitians to rate uploaded recipe based on nutrition values.

## 1.2.3 Community Recipe Sharing
- **1.2.3.1:** The system shall provide step-by-step guides for meal preparation for each recipe.
- **1.2.3.2:** The system shall display detailed cost breakdowns per serving for each recipe.
- **1.2.3.3:** The system shall display detailed ingredient lists for each meal recipe, including quantities (e.g., grams, liters), allergen information, and market-specific prices
- **1.2.3.4:** The system shall provide a ranking system that enables users to comment on and rate recipes based on taste and difficulty.
- **1.2.3.5:** The system shall ensure that media are correctly displayed with recipe details.

## 1.2.4 Meal Planning
- **1.2.4.1:** The system shall display random recipes to user from the database that fit the budget entered by the user for breakfast, lunch, and dinner.
- **1.2.4.2:** The system shall be capable of generating a meal plan based on the ingredients available to the user.
- **1.2.4.3:** The system shall provide a warning when the user's selections exceed the budget.
- **1.2.4.4:** The system shall classify recipes according to their meal tags.
- **1.2.4.5:** The system shall display user current meal plan.
- **1.2.4.6:** The system shall filter through suggested meal plans based on prices and preferences.
- **1.2.4.7:** The system shall generate shopping lists based on selected meal plan.
- **1.2.4.8:** The system shall calculate the associated shopping list.
- **1.2.4.9:** The system shall display total cost of the associated shopping list.
- **1.2.4.10:** The system shall indicate the retailers from which the items on the shopping list can be purchased.
- **1.2.4.11:** The system shall detect potential allergens and provide warnings.

## 1.2.5 Administration
- **1.2.5.1:** The system shall provide a flag system for each page.
- **1.2.5.2:** The system shall provide an interface for a system admin to check flags and perform only the operations they are authorized for.
----------

# **2. Non-Functional Requirements**  

### **2.1 Performance and Responsiveness**  
   - 2.1.1 The main website page shall load within 5 seconds.  
   - 2.1.2 The mobile app shall launch within 5 seconds.  
   - 2.1.3 The system shall handle up to 1000 concurrent users.  

### **2.2 Security and Privacy**  
   - 2.2.1 Passwords shall be stored securely using hashing.  
   - 2.2.2 Credit card information must be encrypted using industry-standard encryption (e.g., AES-256).  
   - 2.2.3 Access to user information shall be protected by a secure authentication method (e.g., multi-factor authentication).  
   - 2.2.4 The system shall comply with applicable data protection regulations (e.g., GDPR, KVKK).  
   - 2.2.5 The system shall securely remove all personal information from the platform’s database upon account deletion to ensure user privacy.  
  - 2.2.6 The system shall ensure that any shared content (such as recipes or meal plans) is deleted as part of the account deletion process. 
### **2.3 Usability and Accessibility**  
   - 2.3.1 There shall be a simple help section to assist users in navigating the platform.  
   - 2.3.2 There shall be a FAQ page

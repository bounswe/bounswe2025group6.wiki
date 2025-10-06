# **Glossary**

-   **Meal Planner:** A system feature that helps users organize their meals for a specific period, such as a day, a week, or a custom timeframe, by selecting and scheduling recipes.
-   **Allergen Information:** A detailed list of potential allergens present in ingredients and recipes, helping users with dietary restrictions avoid harmful substances.
-   **Budget Grocery:** A category of groceries that are affordable and cost-effective, offering budget-friendly ingredient options for meals.
- **Large Grocery Markets:** Big supermarket chains that offer a wide range of food products and ingredients.
- **Local Markets:** Independent grocery stores that are smaller in size compared to supermarket chains.
- **Shopping List:** A list generated for a selected meal, detailing the necessary ingredients.  
- **Non-Registered User:** A Non-Registered User refers to a visitor on the sign-in page who cannot access the platform's functionalities.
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

   - 1.1.1.1.1 Users shall be able to register only if they provide a unique username, a valid email address, a password, and accept the Terms of Use and Privacy Policy.  

 - #### **1.1.1.2 Login Requirements**

   - 1.1.1.2.1 Registered users shall be able to log in using their registered credentials.
   - 1.1.1.2.2 Registered users shall be able to log out from the system.  

### **1.1.2 Profile Management**
   - 1.1.2.1 Registered users shall be able to view their profile page.      
   - 1.1.2.2 Registered users shall be able to specify food allergies (e.g., nuts, dairy, gluten, shellfish), which the system shall use to filter out incompatible recipes and provide personalized recipe recommendations accordingly.
   - 1.1.2.3 Registered users shall be able to upload, update, and remove their profile photo.  
   - 1.1.2.4 Registered users should be able to change their username and password.  
   - 1.1.2.5 Registered users shall be able to update their email address.
   - 1.1.2.6 Registered users shall be able to manage their notification preferences via on/off toggles for different types of email notifications, including when a followed user or dietitian posts new content such as a recipe or comment; when another user bookmarks one of their recipes; when a user rates their recipe; when someone replies to a forum discussion they created; when someone replies to a Q&A post they created; and when a new user follows them.
   - 1.1.2.7 Registered users shall have the option to set their profile visibility to public or private.
   - 1.1.2.8 Registered users shall have a section in their profile displaying achievements, including the total number of recipes they have created; the average rating across all their recipes; and the total number of bookmarks received for their recipes.
   - 1.1.2.9 Registered users should have the option to display badges (Home Cook, Experienced Home Cook) on their profile.
   - 1.1.2.10 Registered users shall be able to permanently delete their account through account settings.
   - 1.1.2.11 Users shall be able to reset their password via email.
   - 1.1.2.12 Registered users shall have a "Bookmarked Recipes" section in their profile, where they can save and access selected recipes for future reference.
-   1.1.2.13 Registered users shall be able to specify accessibility-related needs/disabilities (e.g. color blindness, blindness, etc.).   
-   1.1.2.14 Registered users shall be able to select their preferred application language(s).    
-   1.1.2.15 Registered users shall be able to select their preferred date format (e.g. DD/MM/YYYY, MM/DD/YYYY).  
-   1.1.2.16 Registered users shall be able to select their preferred number format (e.g. decimal separator, thousands grouping).  
-   1.1.2.17 Registered users shall be able to select their preferred currency.  
-   1.1.2.18 Registered users shall be able to provide their date of birth.  
-   1.1.2.19 Registered users shall be able to provide their nationality, or choose not to disclose it by selecting the “Do not specify” option. 
-   1.1.2.20 Registered users shall be able to report harmful comments (e.g. spam, profanity, harassment). 
-   1.1.2.21 Registered users may be able to appeal (object to) a ban imposed on their account, with the appeal addressed by an administrator.  
-   1.1.2.22 Registered users shall be able to upload images for their recipes.

### **1.1.3 User Types**

 - #### **1.1.3.1 Non Registered User**
   - 1.1.3.1.1 Non-registered users shall be able to register.
   - 1.1.3.1.2 Non-registered users shall be able to see Terms of Use and Privacy Policy.
   - 1.1.3.1.3 Non-registered users shall be able to initiate a password reset process by providing their email, which the system shall use to send a secure reset link.
 - #### **1.1.3.2 Registered User**
   - 1.1.3.2.1 Registered users shall inherit all non-registered user requirements.
   - 1.1.3.2.2 Registered users shall be able to browse recipes, nutrition tips, and the local resource directory.
   - 1.1.3.2.3 Registered users shall be able to comment on recipes and discussions
   - 1.1.3.2.4 Registered users shall be able to like recipes.
   - 1.1.3.2.5 Registered users shall be able to follow/unfollow other registered users.
   - 1.1.3.2.6 Registered users shall be able to view the meal plans of the users they follow, based on the visibility settings set by the followed user.
   - 1.1.3.2.7 Registered users shall be able to create, edit, and delete personal meal plans.
   - 1.1.3.2.8 Registered users shall be able to create, edit, and delete recipes with cost breakdowns.    
   - 1.1.3.2.9 Registered users shall be able to bookmark recipes and meal plans.  
   - 1.1.3.2.10 Registered users shall be able to delete their comments on recipes and retract their likes from recipes.	
   - 1.1.3.2.11 Registered users shall be able to rate recipes based on taste and difficulty.  
   - 1.1.3.2.12 Registered users shall gain the role of home cook if they provide 5 recipes that are approved by a dietitian user.
   - 1.1.3.2.13 Registered users shall be able to ask questions on the Q&A page.

  - #### **1.1.3.3 Dietitian**
       - 1.1.3.3.1 Dietitians shall inherit all registered user requirements.
       - 1.1.3.3.2 Dietitians shall upload a verification document for validation of their account. 
       - 1.1.3.3.4 Dietitians shall be able to rate recipes on a 1–5 scale in terms of healthiness.
       - 1.1.3.3.5 Dietitians shall have a personal profile page within the system to display their professional information (name, university/college where they obtained their degree(s), areas of expertise, phone number, email, clinic location, and website link.)
       - 1.1.3.3.6 Dietitians shall be able to answer questions on the Q&A page.
       - 1.1.3.3.7 Dietitians shall be able to provide nutrition tips on the Q&A page.

   - #### **1.1.3.4 Home Cook**
       - 1.1.3.4.1 Home cooks shall inherit all registered user requirements.
       - 1.1.3.4.2 Home cooks shall be able to submit recipes for featured recognition.
       - 1.1.3.4.3 Home cooks shall be able to provide cooking tips and reviews.
       - 1.1.3.4.4 Home cooks shall be able to create, edit, and delete meal plans.
       - 1.1.3.4.5 Home cooks shall have an experience field to indicate cooking expertise level.
       - 1.1.3.4.6 Home cooks shall gain the title of experienced cook if they have uploaded more than 20 recipes. 

 - #### **1.1.3.5 Admin**
   - 1.1.3.5.1 Admins shall be able to remove user accounts. 
   - 1.1.3.5.2 Admins shall be able to temporarily or permanently ban user accounts. 
   - 1.1.3.5.3 Admins shall be able to remove user-generated content.  
   - 1.1.3.5.4 Admins shall be able to update local resource listings (food banks, farmers' markets).  
   - 1.1.3.5.5 Admins shall be able to manage reported content and user issues.

----------

## 1.2 System Requirements

### 1.2.1 Budget Grocery Search & Comparison
- **1.2.1.1**: The system shall allow users to search for grocery products across multiple retailers by category, name, or price, using an accessible interface with text alternatives, clear contrast, and keyboard navigation. Search inputs shall support local formats for currency and language.  
- **1.2.1.2**: The system shall allow users to compare the prices of grocery products among retailers in an accessible table or list with clear labels and screen-reader support. Comparison data shall use standard formats for sharing across platforms.  
- **1.2.1.3**: The system shall update and display up-to-date stock availability for each product with text-based updates and icon descriptions, supporting notifications for smart devices where applicable.  
- **1.2.1.4**: The system shall update and display up-to-date pricing data for each product in the user’s local currency format with clear, accessible labels.  
- **1.2.1.5**: The system shall allow users to filter search results based on dietary restrictions, preferences, and budget limits, with accessible controls and diverse dietary options.  
- **1.2.1.6**: The system shall maintain a searchable directory of local food banks and farmers’ markets, with metadata like distance and hours in accessible text and multilingual formats.  
- **1.2.1.7**: The system shall refresh retailer price and stock data every 3 months, securing data with encryption and documenting updates transparently.  
- **1.2.1.8**: If the upstream API is unreachable, the system shall use the most recent data, notify users accessibly, and secure cached data.  
- **1.2.1.9**: The system shall refresh the local-food directory via automated web-crawl every 3 months, including accessible metadata and multilingual support, with transparent processes.  
- **1.2.1.10**: The system shall enable users to search and filter the local-food directory based on metadata like distance and hours, using accessible controls and diverse output formats.  

### 1.2.2 Nutrition Education
- **1.2.2.1**: The system shall provide a dedicated Q&A page where users can post questions related to healthy eating and nutrition, using accessible forms that support screen readers and keyboard navigation.  
- **1.2.2.2**: The system shall restrict responses to user questions on the Q&A page to verified dietitians only, with their answers highlighted or prioritized, and shall clearly indicate verification status in an accessible format.  
- **1.2.2.3**: The system shall allow verified dietitians to rate recipes based on nutrition values, using fair and transparent rating criteria.  
- **1.2.2.4**: The system shall allow registered users to access nutrition tips based on their food allergies, presented in accessible and multilingual formats.  
- **1.2.2.5**: The system shall store and present nutrition-related content in compliance with WCAG 2.1 AA standards, including text alternatives for non-text content, sufficient contrast, and scalable text.  
- **1.2.2.6**: The system shall support internationalization (i18n) by displaying nutrition tips and Q&A content in the user’s preferred language and locale-specific formats.  
- **1.2.2.7**: The system shall provide transparent documentation of moderation rules for Q&A content to ensure fairness and non-discrimination.  

### 1.2.3 Community Recipe Sharing
- **1.2.3.1**: The system shall provide step-by-step guides for meal preparation for each recipe, formatted for accessibility and multilingual support.  
- **1.2.3.2**: The system shall display detailed cost breakdowns per serving for each recipe, using the user’s local currency and accessible tables.  
- **1.2.3.3**: The system shall display detailed ingredient lists for each recipe, including quantities, allergen information, and market-specific prices, with accessible allergen warnings.  
- **1.2.3.4**: The system shall provide a ranking system that enables users to comment on and rate recipes based on taste and difficulty, with accessible input forms and moderation for harmful or exclusionary content.  
- **1.2.3.5**: The system shall ensure that media are correctly displayed with recipe details, using broadly supported formats.  
- **1.2.3.6**: The system shall ensure that images and videos are displayed at a high enough quality and within common aspect ratios to appear sharp, undistorted, and smoothly playable on modern devices.  
- **1.2.3.7**: The system shall ensure that all media assets include descriptive alternative text for accessibility and that a visually appropriate placeholder thumbnail is displayed if a media asset fails to load.  
- **1.2.3.8**: The system shall provide accessible options for recipe presentation, including text, visual, and audio formats, to support diverse user needs.  
- **1.2.3.9**: The system shall support activity feeds (based on Activity Streams 2.0) to represent recipe-sharing activities (e.g., uploads, ratings, comments) in a standardized and interoperable format.  
- **1.2.3.10**: The system shall highlight positive contributions (e.g., recipe quality, constructive comments) through acknowledgments such as badges or reactions, while ensuring moderation against harmful content.  
- **1.2.3.11**: The system shall provide transparent community guidelines and fair moderation processes to handle harmful behavior such as harassment, spam, or exclusionary practices.  

### 1.2.4 Meal Planning
- **1.2.4.1**: The system shall display random recipes fitting the user’s budget for breakfast, lunch, and dinner, in accessible and local formats.  
- **1.2.4.2**: The system shall generate meal plans based on user ingredients, using accessible interfaces and fair recipe selection.  
- **1.2.4.3**: The system shall warn users if selections exceed the budget, using accessible alerts and local currency formats.  
- **1.2.4.4**: The system shall classify recipes by meal tags, with accessible labels and diverse dietary options.  
- **1.2.4.5**: The system shall display the user’s meal plan accessibly, with text, visual, or audio options.  
- **1.2.4.6**: The system shall filter meal plans by price and preferences, using accessible controls and fair algorithms.  
- **1.2.4.7**: The system shall generate shopping lists from meal plans, in accessible and local formats.  
- **1.2.4.8**: The system shall calculate shopping lists transparently, with accessible and local currency displays.  
- **1.2.4.9**: The system shall display the total cost of shopping lists accessibly, in local currency.  
- **1.2.4.10**: The system shall indicate retailers for shopping list items, with accessible links and standard sharing formats.  
- **1.2.4.11**: The system shall detect allergens and provide accessible warnings, inclusive of diverse needs.  
- **1.2.4.12**: The system shall retrieve meal plans from data sources, filtering by budget, nutrition, and allergies, with accessible interfaces and fair algorithms.  
- **1.2.4.13**: The system shall prioritize meal plans by cost, preferences, and availability, with fair and transparent criteria.  

### 1.2.5 Administration
- **1.2.5.1**: The system shall provide a flag system for each page, with accessible controls and four flag types—Inappropriate, Spam, Copyright, Incorrect Data—creating review queue entries (Open, In Review, Resolved), aligned with community moderation.  
- **1.2.5.2**: The system shall provide an accessible interface for administrators to review flags and perform authorized actions, with transparent documentation.  
- **1.2.5.3**: The system shall display a warning that account deletion is permanent, removing all user data, in accessible and multilingual formats.  
- **1.2.5.4**: The system shall process account deletion securely, removing all data with encryption.  
- **1.2.5.5**: The system shall display a confirmation message after account deletion, in accessible and local formats.  
- **1.2.5.6**: If deletion fails due to errors, the system shall log the error securely, notify users accessibly, and allow retry.  



----------

# **2. Non-Functional Requirements**  

### **2.1 Performance and Responsiveness**  
- 2.1.1 The main website page shall load within 5 seconds.  
- 2.1.2 The mobile app shall launch within 5 seconds.  
- 2.1.3 The system shall be able to serve up to 1000 concurrent users.  
- 2.1.4 The system shall maintain responsive performance across different network conditions (3G, 4G, WiFi).  
- 2.1.5 The system shall respond to user interactions within 1 second under normal load conditions.  

### **2.2 Security and Privacy**  
- 2.2.1 Passwords shall have a minimum length of 8 characters, include at least one uppercase letter, one lowercase letter, and one number.   
- 2.2.2 Access to user information should be able to be protected by a secure authentication method (e.g., multi-factor authentication).  
- 2.2.3 The system shall comply with applicable data protection regulations (e.g., GDPR, KVKK).  
- 2.2.4 The system shall securely remove all personal information from the platform’s database upon account deletion to ensure user privacy.  
- 2.2.5 The system shall ensure that any shared content (such as recipes or meal plans) is deleted as part of the account deletion process.  
- 2.2.6 The system shall encrypt sensitive data at rest using industry-standard encryption algorithms (SHA-256 or higher).  
- 2.2.7 The system shall encrypt all sensitive data in transit using TLS(HTTPS) 1.3 or higher.  
- 2.2.8 The system shall implement CSRF protection for all state-changing operations.  
- 2.2.9 The system shall maintain audit logs with a minimum retention period of 1 year for compliance purposes.  
- 2.2.10 The system shall implement session timeout after 30 minutes of inactivity.  
- 2.2.11 The system shall anonymize or pseudonymize user data when used for analytics or reporting purposes.  
- 2.2.12 API endpoints shall implement rate limiting (100 requests per hour per user) to prevent abuse.  
- 2.2.13 Failed login attempts shall be limited to 5 attempts per 15 minutes with temporary account lockout.

### **2.3 Usability and Accessibility**  
- 2.3.1 The system shall be usable by individuals with varying levels of technical expertise, from novice to advanced users.  
- 2.3.2 The system shall provide feedback to user actions within 1 second.  

## **2.4 Accessibility**
- 2.4.1 The system shall conform to Web Content Accessibility Guidelines (WCAG) 2.1 Level AA standards.
- 2.4.2 The system shall maintain a minimum color contrast ratio of 4.5:1 for normal text and 3:1 for large text.
- 2.4.3 The system shall support text scaling up to 200% without loss of content or functionality.
- 2.4.4 The system shall be fully operable through keyboard interface without requiring specific timings for individual keystrokes.
- 2.4.5 The system shall be compatible with major assistive technologies including screen readers (JAWS, NVDA, VoiceOver).

### **2.5 Internationalization**
   - 2.5.1 The system shall support Unicode (UTF-8) encoding for all text content.
   - 2.5.2 The system shall render both left-to-right (LTR) and right-to-left (RTL) text without layout corruption or visual artifacts.
   - 2.5.3 The system shall conform to BCP 47 language tag standards for all language identifiers.
   - 2.5.4 The system shall format all date, time, number, and currency displays according to ISO 8601, ISO 4217, and CLDR (Common Locale Data Repository) standards.
   - 2.5.5 The system shall maintain text readability and UI element positioning when switching between different writing systems (Latin, Arabic, Cyrillic, etc.).


## **2.6 Interoperability**
- 2.6.1 The system shall conform to Activity Streams 2.0 specification for representing user activities.
- 2.6.2 The system shall conform to RESTful API design principles using standard HTTP methods and status codes.
- 2.6.3 All data exports shall use standardized formats (JSON, JSON-LD, CSV) conforming to relevant specifications.
- 2.6.4 The system shall use standard media types (MIME types) for all content negotiation.

## **2.7 Maintainability**
- 2.7.1 The system codebase shall maintain a minimum of 70% test coverage.
- 2.7.2 The system shall use semantic versioning for all API releases.
- 2.7.3 The system shall maintain comprehensive API documentation conforming to OpenAPI 3.0 specification.
- 2.7.4 The system shall log all errors and exceptions with its context for debugging.
- 2.7.5 The system architecture shall support horizontal scaling to accommodate increased user load.
- 2.7.6 The system shall maintain 99.5% uptime availability during business hours.


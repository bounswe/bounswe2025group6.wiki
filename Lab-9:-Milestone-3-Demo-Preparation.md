### Demo-Data Strategy (Content & Use-Case Alignment)

Below is the structured data plan following the required labels: **User Roles**, **Pre-populated State**, and **Edge Case Data**.  
Edge cases now describe **what data we will add** to demonstrate each scenario — not the system behavior.

---

#### 1. Q&A Module

**User Roles:**  
- A regular user who asks nutrition-related questions.  
- A dietitian who provides expert answers.

**Pre-populated State:**  
- Multiple existing Q&A threads with realistic user interactions.  
- One question prepared specifically for showing answer flow.

**Edge Case Data:**  
- We will include **two separate answers from the same dietitian on a single question** to demonstrate the “dietitian answers same question twice” edge case.

---

#### 2. Dietitian Profile (With Photo & Activity History)

**User Roles:**  
- A dietitian whose profile will be used in the live demo.  
- A regular user who previously interacted with this dietitian.

**Pre-populated State:**  
- Completed tasks, ratings, and interaction history for the dietitian.  
- At least one visible recommendation or activity entry.

**Edge Case Data:**  
- We will create a **dietitian account with no uploaded profile photo** so the UI displays the placeholder photo during the demo.

---

#### 3. Regular User Content (Recipes & Meal Plans)

**User Roles:**  
- A regular user who has created recipes and meal plans.  
- Additional users who interacted with those recipes.

**Pre-populated State:**  
- At least one detailed recipe with image and ingredients.  
- A pre-built weekly meal plan linked to that recipe.

**Edge Case Data:**  
- We will add a **regular user account that attempts to interact with the Q&A thread**, showing that this user has an “attempted answer” state to demonstrate the edge case (e.g., logged attempt in demo notes or scenario setup).

---

#### 4. Meal Planning Scenario (Family Size & Shopping List)

**User Roles:**  
- A regular user preparing meals for their household.

**Pre-populated State:**  
- A selected recipe already connected to the planner.  
- Ingredients scaled for a typical serving example.

**Edge Case Data:**  
- We will include a **meal planning scenario where the family size field is left empty** so the system uses the default serving size when generating the plan and shopping list.


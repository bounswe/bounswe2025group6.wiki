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

### Demo plan (Presentation flow & Key scenarios)
#### 🎥 Student Budget Diet App – 12 Minute Presentation Script  
#### (Celil: 7 Minutes / Talha: 5 Minutes)

0:00 – 0:45 (Celil): Introduction of the Student Budget Diet App. Explain that the app is built for low-budget students who want cheap, safe, high-protein meals in shared houses.  

0:45 – 1:15 (Celil): Login as the student user. Show the home screen and main navigation.  

1:15 – 1:45 (Celil): Student notices that the username is random and ugly. Navigate to the Profile Page.  

1:45 – 2:15 (Celil): Edit the username from the profile settings and save the changes.  

2:15 – 2:45 (Celil): Click on the profile photo, demonstrate that the profile photo can be zoomed, then exit the profile page.  

2:45 – 3:30 (Celil): Navigate to the Meal Planner. Demonstrate filtering for Dinner, Max Budget = 150 TL, and High Protein. Explain that the student avoids expensive streets and wants safe cheap food.  

3:30 – 4:00 (Celil): Open the Diet Info filter. Apply both High Protein and Vegan filters together. Show that only chickpea (nohut) recipes appear as a result.  

4:00 – 4:45 (Celil): Enter the chickpea recipe detail page. Scroll through ingredients, steps, and protein value (minimum 30g). Mention that the student used to cook random menemen with messy steps before.  

4:45 – 5:15 (Celil): Click the Share Recipe button and share the recipe to the group chat with friends living in the same student house.  

5:15 – 5:45 (Celil): Click Add to Shopping List. Select Portion = 3 people. Demonstrate that ingredient quantities automatically update for three people.  

5:45 – 6:15 (Celil): Decide not to share the shopping list and explain that it will only be used personally.  

6:15 – 6:45 (Celil): Navigate to the Q/A Page. Type and submit the public question: “Is animal protein and plant protein the same?”  

6:45 – 7:00 (Celil): Navigate to Add Recipe. Briefly explain that good cheap recipes are rare and this one was tested last night.  

---  

7:00 – 7:45 (Talha): Switch user context to a professional dietitian who has just finished work and opens the app during free time.  

7:45 – 8:45 (Talha): Open the Q/A Page and select the student’s question about animal vs plant protein. Read the full question on screen.  

8:45 – 9:45 (Talha): Answer the question by explaining amino acid differences, bioavailability, digestion, and why mixing both protein sources is ideal.  

9:45 – 10:30 (Talha): Click on Celil’s profile from the Q/A page. Zoom in on the profile photo and notice the dog eating bread. Exit the profile page.  

10:30 – 11:15 (Talha): Navigate to New Recipes. Open a good-quality recipe and give it a positive Health Rating with a short explanation.  

11:15 – 12:00 (Talha): Open a bad-quality recipe, scroll through unhealthy content, write a long warning comment, and click Report Recipe to complete moderation.

# Participants
- [x] Celil Özkan
- [x] Özgür Savaşçıoğlu
- [x] Cem Sarpkaya

# Features to implement

## OZGUR

### 1.1.2.13 – 1.1.2.22
- Profile update: currency, language, and date format (optional for create and update).

### 2.2.10
- The system shall implement session timeout after 30 minutes of inactivity.

### 2.2.13
- Failed login attempts shall be limited to **5 attempts within 15 minutes**, after which the account will be temporarily locked.

### 2.2.2
- Access to user information should be able to be protected by a secure authentication method (e.g., multi-factor authentication). 

---

## CELIL

### 1.1.2.22
- Registered users shall be able to upload images for their recipes.

### 2.2.11 
- The system shall anonymize or pseudonymize user data when used for analytics or reporting purposes. Backend will provide only one get endpoint (number of users, recipes, ingredients, posts, comments)

### 2.2.12
- API endpoints shall implement **rate limiting** (100 requests per hour per user) to prevent abuse.

---

## CEM

- All traffic shall be redirected from **HTTP → HTTPS**.
- Fix pagination logic. Currently filters works only for current page.

---

## CELIL & OZGUR & CEM

- Backend-only endpoints will be developed for both **mobile** and **frontend** clients.

---

## Other Milestones

### First Milestone 

#### Admin & Reporting
- Posts and comments will have a **Report** button.
- When reported:
  - Create a model of reported item (item id, reported item id, reported item type (post, comment, recipe), reason (multichoice harrasment, nudity, other), status (waiting, resolved)
  - Admin will have a dedicated page to view **only reported posts/comments/recipes**.
  - Admin must review and take action:
    - If problematic → mark as deleted (soft delete) and status resolved.
    - If not problematic → status resolved, no action.
- Admin can **create accounts** and **log in**.

### Second Milestone

#### Ingredient Prices
- Each ingredient will have **price fields for 4 markets**. (A101, Migros ...)
- Meal prices will be calculated based on these ingredient prices.
- Prices will be stored in **base units** (e.g., “100 g flour = 0.02 TRY”).

#### Meal Planner
- A meal planning feature will be implemented.

### Third Milestone

### Other Requirements
- Only dietitians can update the **health rate**.
- Dietitians can approve recipes.
  - If a user has ≥ **5 approved recipes** → status changes to **Home Cook**.
  - If a user has ≥ **10 approved recipes** → status changes to **Experienced Cook**.

#### Q/A Page Endpoints
- A forum like page.
- Users can ask questions.
- Only dietitians can provide answers.

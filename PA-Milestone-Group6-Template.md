# Milestone Report – Practice Application Milestone

---

## 1. Executive Summary

### (a) Project overview & status

**Project Name:** Affordable & Healthy Eating Hub (Fithub)  

**Scope:** A full-stack platform that enables users to discover, share and plan healthy, budget-friendly meals; compare grocery prices across markets; interact in a community forum; and receive expert nutritional guidance from certified dietitians.  

**Current Status:**  
- **Backend:** All core REST endpoints for recipes and ingredients are implemented, documented via Swagger, and secured with JWT.  
- **Frontend:** Recipe list/detail and ingredient list/detail pages are integrated with real backend APIs; basic create/update flows wired up.  
- **Mobile:** Initial React Native screens for recipe browsing and ingredient selection are prototyped.  
- **Project Management:** Issue tracking and labeling fully migrated to GitHub Scrum Board for transparent prioritization; Wiki restructured with all major artifacts linked.  

### (b) Deliverables status

| Deliverable                          | Status        | Notes                                                                          |
|--------------------------------------|---------------|--------------------------------------------------------------------------------|
| Milestone report                     | In progress   | Template and draft sections created; awaiting team contributions               |
| Project repository                   | In progress   | Code & issues in place; final verification of PR links pending                 |
| Wiki documentation                   | In progress   | Landing page reorganized; core artifact pages added                            |
| Communication plan                   | Complete      | `Wiki/Communication-Plan`                                                      |
| Requirements                         | Complete      | `Wiki/Requirements`                                                            |
| Mockups & scenarios                  | In progress   | 18 scenarios in wiki; images & templates being refined                          |
| Research                             | Complete      | Key tools, benchmarks, and domain studies documented                            |
| Meeting notes                        | Complete      | Notes for Meetings 1–12 in `Wiki/Meeting-Notes-*`                                |
| Project plan                         | Complete      | GitHub Roadmap tracked in Scrum Board #85                                      |
| Web frontend implementation          | Complete      | Basic UIs and Recipe/Ingredient API integration                                 |
| Mobile frontend implementation       | In progress   | Initial screens built; further feature integration pending                      |
| Backend implementation               | Complete      | Full CRUD recipes & read-only ingredients endpoints exposed via Swagger         |
| Database (PostgreSQL & MySQL)        | In progress   | Schemas defined; migrations pending                                             |
| Demo video (3–5 min)                 | Pending       | To be recorded and committed by May 12                                          |
| Demo presentation (live session)     | Pending       | Date TBD; will be scheduled and announced                                       |

### (c) Key decisions & conventions

- **Issue Management:**  
  - **Issue tracking & labeling** moved to GitHub Scrum Board ([Project 85](https://github.com/orgs/bounswe/projects/85)) to visualize workflow, prioritize tasks and minimize per-issue labels.  
  - PR template and review workflow  
- **Meetings:**  
  - Weekly Scrum on Mondays at 10 AM  
  - Sub-team syncs via WhatsApp  
- **Wiki Documentation:**  
  - All artifacts organized under “📚 Project Artifacts” landing page  
  - Milestone reports in `/wiki/Milestone-Reports`

### (d) Challenges & mitigation
- **API authentication errors**: improved error messages and centralized token handling.
- **Coordination across subteams**: established subgroup WhatsApp channels.


_Add some_

---

## 2. Project Plan

> _Link to your high-level roadmap or Gantt chart._

- **GitHub Roadmap**: https://github.com/orgs/bounswe/projects/85  
- **Project Libre file**: [Download here](../path/to/ProjectPlan.xml)  
- **Milestones**:  
  - [1st Milestone: Review Requirements, Basic Implementation:](https://github.com/bounswe/bounswe2025group6/milestone/1) 02-May-2025  
  - [2nd Milestone: Core Functionality Implementation:](https://github.com/bounswe/bounswe2025group6/milestone/2) 15-May-2025  

---

## 3. Team Contributions

> _Click on your name to expand and fill your contributions._

<details>
<summary>Celil Özkan (Backend)</summary>

| Contributions                                                                      | Related Issue    | Code Reference                                                                                                                   |
|------------------------------------------------------------------------------------|------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Designed & implemented Use Case & Class diagrams                                   | #60, #61         | [UML Use Case Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Use-Case-Diagram)                                   |
| Set up Django models for recipes & ingredients                                     | #113             | [models.py](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/backend/app/models.py#L10-L50)                                 |
| Wrote API documentation for ingredient endpoints                                   | #199             | [ingredients_documentations.md](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/backend/docs/ingredients_documentations.md#L5-L30) |
| …                                                                                  | …                | …                                                                                                                                |

</details>

<details>
<summary>Cem Sarpkaya (Backend)</summary>

| Contributions                                                                      | Related Issue    | Code Reference                                                                                                     |
|------------------------------------------------------------------------------------|------------------|--------------------------------------------------------------------------------------------------------------------|
| Implemented authentication system & JWT handling                                    | #45              | [auth.py](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/backend/app/auth.py#L1-L40)                        |
| Developed follow/unfollow & like endpoints                                         | #78, #92         | [views.py](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/backend/app/views.py#L75-L100)                   |
| …                                                                                  | …                | …                                                                                                                  |

</details>

<details>
<summary>Özgür Savaşçıoğlu (Backend)</summary>

| Contributions                                                                      | Related Issue    | Code Reference                                                                                                       |
|------------------------------------------------------------------------------------|------------------|----------------------------------------------------------------------------------------------------------------------|
| Created meal planner & shopping list generation logic                              | #102             | [services.py](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/backend/app/services.py#L120-L160)               |
| Wrote ingredient search & filter APIs                                              | #199             | [views.py](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/backend/app/views.py#L45-L70)                     |
| …                                                                                  | …                | …                                                                                                                    |

</details>

<details>
<summary>Ahmet Hacıoğlu (Frontend)</summary>

| Contributions                                                                      | Related Issue    | Code Reference                                                                                                                       |
|------------------------------------------------------------------------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Built RecipeDetail & RecipeDiscovery pages                                         | #201             | [RecipeDetailPage.jsx](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/pages/recipes/RecipeDetailPage.jsx#L1-L200) |
| Connected to `/recipes/` & `/recipes/{id}/` endpoints                               | #201             | [recipeService.js](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/services/recipeService.js#L20-L40)              |
| …                                                                                  | …                | …                                                                                                                                   |

</details>

<details>
<summary>Ahmet Selçuk Ersoy (Frontend)</summary>

| Contributions                                                                      | Related Issue    | Code Reference                                                                                                                             |
|------------------------------------------------------------------------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| Developed IngredientsPage & IngredientDetailPage                                   | #199             | [IngredientsPage.jsx](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/pages/ingredients/IngredientsPage.jsx#L1-L100)     |
| Integrated `/ingredients/` & `/ingredients/{id}/` API calls                        | #199             | [ingredientService.js](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/services/ingredientService.js#L1-L20)            |
| …                                                                                  | …                | …                                                                                                                                         |

</details>

<details>
<summary>Bahadır Demirel (Frontend)</summary>

| Contributions                                                                      | Related Issue    | Code Reference                                                                                                                     |
|------------------------------------------------------------------------------------|------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Styled IngredientList component & upload page                                      | #199             | [IngredientList.jsx](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/components/recipe/IngredientList.jsx#L1-L80) |
| Added responsive layouts for mobile views                                          | #90              | [RecipePages.css](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/styles/RecipePages.css#L1-L50)                 |
| …                                                                                  | …                | …                                                                                                                                  |

</details>

<details>
<summary>Muhammed Ekinci (Frontend)</summary>

| Contributions                                                                      | Related Issue    | Code Reference                                                                                                                                  |
|------------------------------------------------------------------------------------|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Implemented bookmark toggle & rating stars components                               | #201             | [RecipeDetailPage.jsx (handleBookmarkToggle)](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/pages/recipes/RecipeDetailPage.jsx#L60-L85) |
| Wrote toast notifications & error handling                                          | #201             | [Toast.jsx](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/components/ui/Toast.jsx#L1-L60)                                      |
| …                                                                                  | …                | …                                                                                                                                               |

</details>

<details>
<summary>Ali Gökçek (Mobile)</summary>

| Contributions                                                                      | Related Issue    | Code Reference                                                                                                             |
|------------------------------------------------------------------------------------|------------------|----------------------------------------------------------------------------------------------------------------------------|
| Set up React Native project & navigation                                           | #150             | [App.js](https://github.com/bounswe/bounswe2025group6/blob/main/mobile/App.js#L1-L30)                                       |
| Built basic recipe list & detail screens                                           | #152             | [RecipeListScreen.js](https://github.com/bounswe/bounswe2025group6/blob/main/mobile/screens/RecipeListScreen.js#L1-L100)     |
| …                                                                                  | …                | …                                                                                                                          |

</details>

<details>
<summary>Seyit Mustafa Demir (Mobile)</summary>

| Contributions                                                                      | Related Issue    | Code Reference                                                                                                            |
|------------------------------------------------------------------------------------|------------------|---------------------------------------------------------------------------------------------------------------------------|
| Added ingredient selection UI & API integration                                    | #155             | [IngredientSelect.js](https://github.com/bounswe/bounswe2025group6/blob/main/mobile/components/IngredientSelect.js#L1-L80) |
| Implemented offline caching for ingredients                                        | #158             | [cache.js](https://github.com/bounswe/bounswe2025group6/blob/main/mobile/utils/cache.js#L1-L50)                            |
| …                                                                                  | …                | …                                                                                                                         |

</details>


---

## 4. Tools & Processes Evaluation

- **GitHub Scrum Board** ([Project 85](https://github.com/orgs/bounswe/projects/85))  
  - _Strengths_: real-time status, drag-and-drop, clear swimlanes  
  - _Improvements_: refine column definitions, enforce WIP limits  

- **Issue Templates**  
  - _Lessons learned_: standardized issues reduce back-and-forth on formatting  

- **Wiki**  
  - _Effectiveness_: centralizes artifacts, needs more interlinking  

- **Tech Stack**  
  - Docker, Django, React, React Native  
  - _Reflections_: Docker simplified environment setup; consider more CI automation  

---

## 5. References

- **Repository**: https://github.com/bounswe/bounswe2025group6/  
- **Scrum Board**: https://github.com/orgs/bounswe/projects/85  
- **Wiki Landing Page**: https://github.com/bounswe/bounswe2025group6/wiki  
- **Personal Pages**:
  - [Celil Özkan (Backend)](https://github.com/bounswe/bounswe2025group6/wiki/Celil-%C3%96zkan)
  - [Cem Sarpkaya (Backend)](https://github.com/bounswe/bounswe2025group6/wiki/Cem-Sarpkaya)
  - [Özgür Savaşçıoğlu (Backend)](https://github.com/bounswe/bounswe2025group6/wiki/%C3%96zg%C3%BCr-Sava%C5%9F%C3%A7%C4%B1o%C4%9Flu)
  - [Ahmet Hacıoğlu (Frontend)](https://github.com/bounswe/bounswe2025group6/wiki/Ahmet-Hac%C4%B1o%C4%9Flu)
  - [Ahmet Selçuk Ersoy (Frontend)](https://github.com/bounswe/bounswe2025group6/wiki/Ahmet-Sel%C3%A7uk-Ersoy)
  - [Bahadır Demirel (Frontend)](https://github.com/bounswe/bounswe2025group6/wiki/Bahad%C4%B1r-Demirel)
  - [Muhammed Ekinci (Frontend)](https://github.com/bounswe/bounswe2025group6/wiki/Muhammed-Ekinci)
  - [Ali Gökçek (Mobile)](https://github.com/bounswe/bounswe2025group6/wiki/Ali-G%C3%B6k%C3%A7ek)
  - [Seyit Mustafa Demir (Mobile)](https://github.com/bounswe/bounswe2025group6/wiki/Seyit-Mustafa-Demir)
- **Communication Plan**: https://github.com/bounswe/bounswe2025group6/wiki/Communication-Plan  
- **Project Plan**: https://github.com/bounswe/bounswe2025group6/wiki/Project-Plan  
- **Requirements**: https://github.com/bounswe/bounswe2025group6/wiki/Requirements 
- **Meeting Notes**:
  - [Meeting Notes 1 (16.02.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-1)
  - [Meeting Notes 2 (24.02.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-2)
  - [Meeting Notes 3 (27.02.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-3)
  - [Meeting Notes 4 (04.03.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-4)
  - [Meeting Notes 5 (06.03.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-5)
  - [Meeting Notes 6 (13.03.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-6)
  - [Meeting Notes 7 (17.03.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-7)
  - [Meeting Notes 8 (21.04.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-8)
  - [Meeting Notes 9 (28.04.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-9)
  - [Meeting Notes 10 (01.05.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-10)
  - [Meeting Notes 11 (06.05.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-11)
- **Backend Subgroup Meeting Notes**:
  - [Backend Meeting Notes 1 (22.04.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Backend-Subgroup-Meeting-Notes-1) 
  - [Backend Meeting Notes 2 (01.05.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Backend-Subgroup-Meeting-Notes-2)
  - Several additional informal/small meetings have also been held.
- **Frontend Subgroup Meeting Notes**:
  - [Frontend Meeting Notes 1 (24.04.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Frontend-Subgroup-Meeting-Notes-1) 
  - [Frontend Meeting Notes 2 (05.05.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Frontend-Subgroup-Meeting-Notes-2)
  - Several additional informal/small meetings have also been held.
- **Mobile Subgroup Meeting Notes**:
  - [Mobile Meeting Notes 1 (29.04.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Mobile-Subgroup-Meeting-Notes-1) 
- **Guidance**:
  - [Requirements](https://github.com/bounswe/bounswe2025group6/wiki/Requirements)
  - [Issue Rules](https://github.com/bounswe/bounswe2025group6/wiki/Issue-Rules)
  - [Elicitation Q&A](https://github.com/bounswe/bounswe2025group6/wiki/Elicitation-Questions-&-Answers)
- **Guidance Drafts**:
  - [Elicitation Questions](https://github.com/bounswe/bounswe2025group6/wiki/Elicitation-Questions)
  - [Project Concept Design](https://github.com/bounswe/bounswe2025group6/wiki/Project-Concept-Design-(Draft))
  - [Backend Endpoints (DRAFT)](https://github.com/bounswe/bounswe2025group6/wiki/Backend-Endpoints-(Draft))
- **UML Diagrams**:
  - [UML Class Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Class-Diagram) 
  - [UML Use Case Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Use-Case-Diagram) 
  - [UML Sequence Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Sequence-Diagram) 

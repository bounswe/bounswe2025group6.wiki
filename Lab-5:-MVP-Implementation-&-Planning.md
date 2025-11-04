# Lab 5: MVP Implementation & Planning

## 1. Goals / Objectives for MVP

- **MVP Goals:**  
  The main goal of the MVP is to deliver the **Meal Planner functionality** along with other key interactive features that form the foundation of the application. The focus is on ensuring that users can plan, manage, and track their meals efficiently while engaging with core features such as following other users and bookmarking recipes.

- **Objectives:**  
  - Implement **Meal Planner** as the central feature of the MVP.  
  - Develop **Bookmark** and **Following** functionalities for user interaction and engagement.  
  - Integrate **Analytics** to track user activities and provide insights.  
  - Support **Rating**, **User Roles**, **Ingredient Translation**, and **Role Patch** mechanisms to enhance usability and personalization.  

- **Justification:**  
  These objectives directly align with the app’s value proposition — providing a personalized, accessible, and interactive platform for meal planning and healthy living. They represent the core user-facing functionalities that demonstrate the product’s usability and readiness for stakeholder validation.

---

## 2. Implementation Plan

### Critical Points
- The most critical functionality is the **Meal Planning system**, as it constitutes the core value of the product.  
- Other essential features include **Bookmarking**, **Following**, and **Analytics**, which enhance personalization and engagement.  
- These were identified as critical through feedback from the previous milestone and customer expectations.

### Issue Tracking
- **Tool(s) Used:**  
  GitHub Project Views  
  - [MVP Milestone View 1](https://github.com/orgs/bounswe/projects/134/views/5?filterQuery=milestone%3A%22CMPE451+MVP+Milestone%22)  
  - [MVP Milestone View 2](https://github.com/orgs/bounswe/projects/134/views/4?filterQuery=milestone%3A%22CMPE451+MVP+Milestone%22+)

- **Tracking Method:**  
  The [roadmap](https://github.com/orgs/bounswe/projects/134/views/4) is managed through GitHub Projects using **labels**, **milestones**, and **views** to visualize progress and dependencies. Each issue is assigned to a team member and linked to the relevant milestone.

### Execution Practice
- **Workflow:**  
  Weekly general meetings are conducted to assign and evaluate issues across all subgroups.  
  Additionally, each subgroup (Frontend, Backend, Mobile) holds its own meeting once per week for focused development and coordination.  

- **Development Practices:**  
  - Iterative issue-based development using feature branches.  
  - Peer reviews on pull requests to ensure code quality and maintain consistent standards.  
  - Regular integration and testing after each major feature implementation.  

- **Team Coordination:**  
  Coordination between teams is managed through GitHub, WhatsApp, and weekly subgroup sync meetings on Google Meet. Each subgroup updates their progress before the general meeting for overall alignment.

### Progress Tracking
- **Tracking Mechanisms:**  
  - GitHub Project Boards and Milestone Views for progress visualization.  
  - Weekly progress summaries and updates during lab sessions.  
  - Issue labeling (e.g., `frontend`, `backend`, `mobile`) for task grouping.

- **Milestone Control:**  
  Milestones are used to monitor deliverables and deadlines. Each milestone concludes with internal testing and integration validation to ensure readiness for customer demos.

---

## 3. Lessons Learned & Mitigation

- **Previous Milestone Lesson:**  
  - Tasks should be completed at least **one week before the deadline** to avoid last-minute issues.  
  - Questions should be prepared before demos and discussed with instructors or customers promptly.  
  - Delayed deployment after merging PRs caused significant time loss.  
  - **Automated production deployment** is essential for efficient testing and integration.  

- **Mitigation Steps:**  
  - Early initiation of all milestone-related work.  
  - Implementing a **weekly automated deployment** process to speed up delivery and testing.  
  - Increasing communication between teams to resolve blockers quickly.  

- **Process Improvements:**  
  - Each issue is reviewed during weekly meetings to ensure progress alignment.  
  - Improved cross-team testing before merging to reduce integration conflicts.  
  - Clearer communication with customers and instructors for feedback loops.

---

## 4. Testing Strategy

### Unit Test Coverage
- **Number of Tests:**  
  - **Mobile:** 10 test files covering major functionalities.  
  - **Backend:** Comprehensive suite of automated tests.  
  - **Frontend:** Partial test coverage to be expanded in upcoming iterations.  

- **Coverage Percentage:**  
  - **Backend:** ~80% coverage (Django test framework).  
  - **Mobile:** ~70% coverage (Flutter built-in test framework).  
  - **Frontend:** ~20% coverage (tests to be extended).  

- **Test Quality Assessment:**  
  - Backend tests are comprehensive and ensure functional accuracy.  
  - Mobile tests cover major interactions, ensuring reliability in UI and data flow.  
  - Frontend tests focus on basic rendering and component functionality, with plans for expansion.  
  - Each developer is responsible for writing corresponding unit tests for their features.

---

## 5. Acceptance Test Plan

### Acceptance Criteria
- **Business/User Acceptance Points:**  
  - Users can plan and manage meals through the Meal Planner feature.  
  - Users can bookmark and follow other users successfully.  
  - System analytics accurately reflect user activities.  
  - The application remains responsive and accessible on all supported devices.

### Validation Approach
- **How You Validate MVP Goals:**  
  - Each user story will be tested based on expected behavior and requirements.  
  - Stakeholders will validate usability during acceptance testing.  
  - Demo sessions will verify that user interactions (bookmarking, following, meal planning) meet the expected functionality.




### Scenarios / Use Cases
- **Scenario 1:** User creates a meal plan with selected recipes and saves it successfully.  
- **Scenario 2:** User bookmarks a recipe and accesses it later from their profile.  
- **Scenario 3:** User follows another user and can view their meal plans.  
- **Scenario 4:** User will be able to see analytics of the site on the dashboard


### Incorporation of Instructor Feedback

**1. Ingredient Price Data for Multiple Markets**  
Feedback indicated that our mock ingredient prices (A101, ŞOK, Migros, BIM) should reflect multiple regions such as the USA and Europe.  
**Response:** We discussed this previous year in CMPE352 with TA Mehmet Özer, who confirmed scraping real data isn’t required. We now use realistic mock data simulating multiple regions and designed the backend to support future real-world integrations. The MVP will include configurable price datasets and country-based cost calculations.

**2. Missing Nutritional Information**  
Feedback noted the lack of nutritional details (carbs, fat, protein, calories).  
**Response:** We agreed and implemented automatic nutritional data generation for all recipes and ingredients. Each recipe now includes these four key metrics, providing users with richer health insights alongside the dietitian’s rating.

**3. Localization and Translation**  
The customer highlighted untranslated dynamic ingredient names and inconsistent language support.  
**Response:** We are extending localization to all dynamic content so that both static and ingredient data appear in the user’s preferred language, ensuring consistent multilingual support across the platform.



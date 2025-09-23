# Milestone Report – Practice Application Milestone

---

## 1. Executive Summary

### (a) Project overview & status

**Project Name:** Affordable & Healthy Eating Hub (Fithub)  

**Scope:** A full-stack platform that enables users to discover, share and plan healthy, budget-friendly meals; compare grocery prices across markets; interact in a community forum; and receive expert nutritional guidance from certified dietitians.  

**Current Status:**  
- **Backend:** All core REST endpoints for recipes, forum, and ingredients are implemented, documented via Swagger, and secured with JWT.  
- **Frontend:** Recipe list/detail and ingredient list/detail pages are integrated with real backend APIs; basic create/update flows wired up.  
- **Mobile:** The mobile app, built with Flutter, is functional with features like recipe browsing, community interaction, and secure authentication. The APK is ready for presentation, and the app has been tested on multiple Android devices to ensure stability.
- **Project Management:** Issue tracking and labeling fully migrated to GitHub Scrum Board for transparent prioritization; Wiki restructured with all major artifacts linked.  

### (b) Deliverables status

| Deliverable                          | Status        | Notes                                                                          |
|--------------------------------------|---------------|--------------------------------------------------------------------------------|
| Milestone report                     | Complete   | Template and draft sections created; awaiting team contributions               |
| Project repository                   | Complete   | Code & issues in place; final verification of PR links pending                 |
| Wiki documentation                   | Complete   | Landing page reorganized; core artifact pages added                            |
| Communication plan                   | Complete      | `Wiki/Communication-Plan`                                                      |
| Requirements                         | Complete      | `Wiki/Requirements`                                                            |
| Mockups & scenarios                  | Complete      | 18 scenarios in wiki; images & templates being refined                          |
| Research                             | Complete      | Key tools, benchmarks, and domain studies documented                            |
| Meeting notes                        | Complete      | Notes for Meetings 1–12 in `Wiki/Meeting-Notes-*`                                |
| Project plan                         | Complete      | GitHub Roadmap tracked in Scrum Board #85                                      |
| Web frontend implementation          | Complete      | Basic UIs and Recipe/Ingredient API integration                                 |
| Mobile frontend implementation       | Complete      | The app is finalized, and the APK is ready for presentation.                    |
| Backend implementation               | Complete      | Full CRUD recipes and forum & read-only ingredients endpoints exposed via Swagger         |
| Database (PostgreSQL & MySQL)        | Complete      | Schemas defined; migrations done                                             |
| Demo video (3–5 min)                 | Complete      | Recorded and committed May15                                          |
| Demo presentation (live session)     | Complete      | Done :15 May                                       |

### (c) Key Decisions & Conventions

- **Issue Management:**  
  - Adopted the **GitHub Scrum Board** ([Project 85](https://github.com/orgs/bounswe/projects/85)) for task tracking, sprint planning, and visual workflow  
  - Reduced the need for excessive labels by using board columns for status tracking  
  - Standardized the development flow with a clear **PR template** and structured **code review process**

- **Meetings:**  
  - Weekly Scrum meetings were held every **Monday at 10 AM**  
  - Sub-team coordination occurred via **WhatsApp**, ensuring fast communication and alignment

- **Documentation Strategy:**  
  - **Backend repository** included internal documentation for:
    - **API endpoints** with example requests/responses
    - JWT usage and structure
    - Integration notes for **Wikidata** filtering
  - **Wiki** served as the primary location for:
    - UML class, use case, and sequence diagrams
    - Subgroup and full-team **meeting notes**
    - **Milestone reports**
    - Shared **lecture notes** relevant to the project

- **Backend Design & Reuse:**  
  - Introduced a reusable **`TimestampedModel`** abstract class (adds `created_at`, `updated_at`, and `deleted_on`) to standardize model behavior  
  - Applied **soft delete** logic across most models instead of physically removing records  
  - Swagger UI was used for easy and interactive endpoint testing

**Backend Technology Stack:**

-   We chose **MySQL** and **Django REST Framework** for the backend.
-   Initially, we manually created our database schema instead of using Django’s auto-generated models. After discussion, we decided to rely solely on **Django migrations** to manage database tables and relationships, which streamlined development and reduced inconsistencies.

**Database Hosting Decisions:**

-   During development, each team member used a local MySQL instance, which led to synchronization issues.
-   We attempted to use an **AWS server**, but encountered billing limitations—our free tier didn’t support a publicly accessible server.
-   Eventually, we deployed a **fully Dockerized version** on **DigitalOcean**, which resolved our hosting and collaboration issues.
-   Later, we migrated to Vultr for reasons described below.

**Deployment:**

-   Latest version is deployed on a server rented from vultr.com, which (unlike DigitalOcean) doesn't block outbound mail ports, so that we could test and display the "register using mail" functionality.
-   All components of the web application (frontend, backend, database servers) are dockerized and each one runs in their own container, on the remote server machine. Orchestration is configured via `docker-compose.yml` file.

**API Design Choices:**

-   We implemented a combination of **function-based views**, **class-based views**, and **ViewSets** in Django REST Framework.
-   Initially, we focused on standalone function-based and class-based views for specific endpoints.
-   As the project evolved, we also adopted **ViewSets** to streamline the creation of generic and custom views for key components such as users, recipes, ingredients, forums, and WikiData integration.
-   This hybrid approach allowed us to balance **flexibility** and **code reusability**, depending on the complexity and requirements of each endpoint.

**Documentation and Communication:**

-   We created **comprehensive documentation** for each endpoint in a dedicated docs folder.
-   We also integrated **Swagger** to provide interactive API documentation, which significantly helped the frontend and mobile teams understand endpoint behavior.

- **Authentication & Authorization:**  
  - Implemented **JWT-based authentication** with role-aware permission logic across endpoints  
  - Included token expiration, renewal mechanisms, and refresh flow

- **Mobile Development:**

  - Native Development Focus: Decided to build with Flutter to allow for a consistent codebase across Android and iOS (though currently focused on Android APK).
  - Component-Based Architecture: Adopted a modular approach for UI components and services to enhance reusability and testability.
  - State Management: Utilized setState for local component state and explored context API for simpler global state needs, avoiding more complex solutions like Redux or BLoC for this project phase.
  - API Integration: Leveraged http package for network requests to the backend, with services structured to handle API interactions.
  - Local Storage: Used flutter_secure_storage for securely storing sensitive data like JWT tokens.
  - Codebase Organization: Adopted a feature-first (or layer-first, specify which) directory structure within the lib folder (e.g., screens/, widgets/, services/, models/). This was decided to improve code discoverability and make it easier for team members to locate and work on specific parts of the application.
  - User Feedback and Experience Conventions: Established common patterns for user feedback, such as displaying modal progress indicators during API calls, using SnackBar widgets for transient notifications (e.g., success messages, minor errors). This aimed to create an intuitive and responsive user experience
  - Debugging and Logging: While print() statements were used for immediate, localized debugging during development, a convention was adopted to use Flutter DevTools, especially the Network Inspector and Widget Inspector, for more thorough investigation of API request/response cycles and UI rendering issues

- **Frontend Development:**
  - Technology Stack: We used React as the core frontend framework, allowing for a component-based architecture that promotes reusability and modularity across the application.
  - Styling Approach: Instead of using external CSS libraries like Bootstrap or Tailwind, we wrote custom CSS tailored to our design needs. The color scheme and overall UI structure were designed to align with the project's branding, aiming for both visual harmony and usability.
  - Testing: For frontend unit testing, we utilized Jest, which allowed us to verify the correctness of core components and logic without relying on full integration tests.
  - Component Design: We built reusable components such as navigation bars, footers, modals, and recipe cards. This modular structure improved development speed and consistency across pages like Recipe Discovery, Recipe Detail, and Profile.
  - API Integration: All frontend pages communicate with the backend via Axios-based API services, covering features like login/register, recipe retrieval, and community interactions.




---

### (d) Challenges & Mitigation

- **Soft Delete vs. Cascade Logic**:  
  - Using `deleted_on` for soft deletes broke default **CASCADE** behaviors (e.g., forum and comment relationships)  
  - Solved with custom delete methods and additional query filtering to simulate cascade behavior for soft-deleted data

- **JWT Token Handling**:  
  - Faced early challenges in managing invalid/expired tokens and securing endpoints  
  - Mitigated by refining authentication middleware and adding structured token refresh logic

- **CORS and CSRF Errors**:  
  - Encountered configuration issues in early stages  
  - Resolved through appropriate Django settings and middleware (e.g., `corsheaders`, CSRF exemption where needed)

- **Backend–Frontend/Mobile Sync**:  
  - Initially, some misalignment on request/response formats slowed integration  
  - Resolved through detailed API docs stored in the codebase and frequent sync meetings  
  - Swagger also helped frontend/mobile teams verify functionality independently

- **Team Size Constraints**:  
  - With a **smaller team of 9**, compared to other groups with 11–12, we had to be efficient with task distribution  
  - Mitigated through strong meeting attendance, fast decision-making, and shared responsibilities

External Disruptions:
•	Between March 19 and April 21, our progress was halted due to extraordinary political developments in Türkiye.
•	After April 21, we regrouped, documented all pending issues, and restructured our workflow.

Team Reorganization:
•	We established dedicated backend, frontend, and mobile teams, and began working intensively to meet project milestones.
•	The time lost created pressure, but we managed to catch up through focused collaboration and clear task distribution.

- **Design Iteration Struggles**:  
  - Initially attempted to finalize model and endpoint designs upfront  
  - However, as requirements evolved, this rigid planning led to overhead from constant revisions  
  - Shifted to a more **agile, iterative approach**, allowing for quicker adaptation

- **Mobile Team - API Response Synchronization:**
  - Ensuring the mobile app's data models correctly matched the evolving backend API response structures, especially with nested data for recipes and ingredients.
  - Mitigate the challenge by regular communication with the backend team, and creating flexible data models in Flutter that could gracefully handle minor variations in API responses. Swagger documentation was also a key reference.

- **Mobile Team - State Management Complexity:**
  - Managing state effectively across different screens (e.g., login status, user profile, community posts) without over-engineering.
  - Started with setState for local UI changes. For global state like authentication, AuthService and StorageService were used to manage tokens and user data, propagating changes through widget rebuilds. This kept complexity manageable for the current scope.

- **Mobile Team - Debugging API Calls**:
  - Identifying issues in API request/response cycles, especially around authentication headers and data parsing, was challenging.
  - Mitigate this challenge by extensive use of print statements during development for debugging network calls, careful inspection of response bodies and status codes, and using Flutter's DevTools for network inspection when possible.
- **Mobile Team - Package and Dependency Management**
  - The Flutter ecosystem is dynamic, with frequent updates to the SDK and third-party packages. Ensuring all chosen packages were compatible with each other and with the current Flutter version, and managing updates without introducing breaking changes, required careful attention
  - Maintained strict control over package versions in pubspec.yaml, pinning them to known stable releases. Before upgrading any package or the Flutter SDK itself, we reviewed changelogs for breaking changes and conducted thorough testing on a separate development branch to catch regressions early. Decisions to introduce new packages involved a quick review by the mobile team for stability and maintenance

- **Frontend Team - Creating Linkage with Backend Endpoints**:
   - At first, our team found it surprisingly challenging to wire the frontend to the backend, even though the backend already exposed a rich set of REST endpoints that we had verified in Swagger. Most of us were completely new to React and HTTP-client libraries, so translating a clear “200 OK” in Swagger into functional fetch or axios calls felt daunting. Simple mistakes—mismatched route paths, overlooked headers, stale JSON payload shapes—cost us hours of debug time. To break the deadlock, we focused on getting a single well-defined pair of endpoints working end-to-end: one GET that retrieved a list and one POST that created a record. Setting up those two calls forced us to standardize our environment variables for the base URL, agree on a lightweight error-handling wrapper, and document a tiny “how to hit the API” snippet for the rest of the team. Once that foundation was stable, momentum shifted dramatically: copy-pasting the proven pattern and tweaking the path or payload was all it took to bring in each subsequent endpoint. By the end of the sprint, nearly every route in the backend was mirrored in the UI, and what started as a bottleneck turned into steady, almost mechanical progress.
---

## 2. Project Plan

- **GitHub Roadmap**: https://github.com/orgs/bounswe/projects/85/views/4  
- **Project Libre file**: [Download here](../path/to/ProjectPlan.xml)  
- **Milestones**:  
  - [1st Milestone: Review Requirements, Basic Implementation:](https://github.com/bounswe/bounswe2025group6/milestone/1) 02-May-2025  
  - [2nd Milestone: Core Functionality Implementation:](https://github.com/bounswe/bounswe2025group6/milestone/2) 15-May-2025  

---

## 3. Team Contributions

<details>
<summary>Celil Özkan (Backend)</summary>

| Contributions                                                                                      | Related Issue/PR                                                                 | Artifact Reference                                                                                                                                                |
|---------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Added **Issue Rules** documentation to guide consistent task creation and assignment              | [#1](https://github.com/bounswe/bounswe2025group6/pull/1)                        | [Issue Rules](https://github.com/bounswe/bounswe2025group6/wiki/Issue-Rules)                                                                                      |
| Created and applied **GitHub Issue Labels**, later deprecated in favor of GitHub Projects          | [#2](https://github.com/bounswe/bounswe2025group6/issues/2)                      | [Labels](https://github.com/bounswe/bounswe2025group6/labels)                                                                                                     |
| Designed the **Issue Template** to standardize issue reporting, reducing friction during reviews   | [#3](https://github.com/bounswe/bounswe2025group6/issues/3)                      | [Issue Template](https://github.com/bounswe/bounswe2025group6/wiki/Issue-Template)                                                                                |
| Built the **Wiki Home Page** for clear access to artifacts and navigation                         | [#4](https://github.com/bounswe/bounswe2025group6/issues/4)                      | [Wiki Home](https://github.com/bounswe/bounswe2025group6/wiki)                                                                                                    |
| Created the **Lecture Notes Template** to ensure consistency in team note-taking                   | [#6](https://github.com/bounswe/bounswe2025group6/issues/6)                      | [Lecture Notes Template](https://github.com/bounswe/bounswe2025group6/wiki/Lecture-Notes-Template)                                                               |
| Documented **Lecture Notes Week 1**, summarizing in-class discussions and decisions                | [#7](https://github.com/bounswe/bounswe2025group6/issues/7)                      | [Lecture Notes Week 1](https://github.com/bounswe/bounswe2025group6/wiki/Lecture-Notes-1)                                                                         |
| Wrote a detailed **self-introduction page** in the wiki                                            | [#15](https://github.com/bounswe/bounswe2025group6/issues/15)                    | [Celil Özkan Personal Page](https://github.com/bounswe/bounswe2025group6/wiki/Celil-%C3%96zkan)                                                                  |
| Added **Team Best Practices**, including templates and behavior conventions                        | [#21](https://github.com/bounswe/bounswe2025group6/pull/21)                      | [Team Best Practices](https://github.com/bounswe/bounswe2025group6/wiki/Team-Best-Practices)                                                                      |
| Performed a **link fix** to correct broken wiki paths                                              | [#22](https://github.com/bounswe/bounswe2025group6/pull/22)                      | [PR #22 Changes](https://github.com/bounswe/bounswe2025group6/pull/22/files)                                                                                      |
| Documented **Lecture Notes Week 2**, continuing weekly team knowledge consolidation                | [#38](https://github.com/bounswe/bounswe2025group6/issues/38)                    | [Lecture Notes Week 2](https://github.com/bounswe/bounswe2025group6/wiki/Lecture-Notes-2)                                                                         |
| Opened **Project Research** issue and contributed with resources before project direction was set  | [#42](https://github.com/bounswe/bounswe2025group6/issues/42)                    | Decision was finalized during the related team meeting                                                                                                            |
| Created a **Weekly Effort Template** to help track each member’s contributions in a structured way | [#57](https://github.com/bounswe/bounswe2025group6/issues/57)                    | [Effort Template](https://github.com/bounswe/bounswe2025group6/wiki/Weekly-Effort-Template)                                                                       |
| Built the **Communication Plan Page**, outlining tools, rhythms, and fallback channels             | [#58](https://github.com/bounswe/bounswe2025group6/issues/58)                    | [Communication Plan](https://github.com/bounswe/bounswe2025group6/wiki/Communication-Plan)                                                                       |
| Participated in **issue commenting, PR reviewing, and coordination discussions**                   | Multiple (via GitHub activity)                                                   | [My Issue Activity](https://github.com/bounswe/bounswe2025group6/issues?q=commenter%3Acelilozknn)                                                                |
| Created the **User Scenario Template** to ensure consistency and clarity across user stories | [#61](https://github.com/bounswe/bounswe2025group6/issues/61)                    | [User Scenario Template](https://github.com/bounswe/bounswe2025group6/wiki/User-Scenario-Template)                                                               |
| Prepared a **Concept-Level Project Design Document**, including structure, goals, and flows  | [#62](https://github.com/bounswe/bounswe2025group6/issues/62)                    | [Concept Project Design](https://github.com/bounswe/bounswe2025group6/wiki/Project-Concept-Design-(Draft))                                                     |
| Documented **Lecture Notes Week 3** to reflect on discussions and plan tracking              | [#66](https://github.com/bounswe/bounswe2025group6/issues/66)                    | [Lecture Notes 3](https://github.com/bounswe/bounswe2025group6/wiki/Lecture-Notes-3)                                                                             |
| Improved **Elicitation Questions** by refining clarity, coverage, and relevance              | [#67](https://github.com/bounswe/bounswe2025group6/issues/67)                    | [Elicitation Questions](https://github.com/bounswe/bounswe2025group6/wiki/Elicitation-Questions)                                                                 |
| Wrote and structured **User Scenarios** for multiple end-user roles                          | [#73](https://github.com/bounswe/bounswe2025group6/issues/73)                    | [Scenario 1](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-1-%E2%80%90-User-Register) [Scenario 2](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-2-%E2%80%90-Dietitian-Register) [Scenario 3](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-3-%E2%80%90-User-Login) [Scenario 4](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-4-%E2%80%90-User-Deletion) [Scenario 5](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-5-%E2%80%90-Upload-&-Edit-Recipe) [Scenario 6](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-6:-Single-Meal-Planning)                                                                       |
| Contributed to updating the **Requirements Document** based on feedback and new insights     | [#75](https://github.com/bounswe/bounswe2025group6/issues/75)                    | [Updated Requirements](https://github.com/bounswe/bounswe2025group6/wiki/Requirements)                                                                           |
| Created **UML Use Case Diagram** covering actors and main interactions                      | [#96](https://github.com/bounswe/bounswe2025group6/issues/96)                    | [Use Case Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Use-Case-Diagram)                                                                            |
| Documented **Meeting Notes Week 7** to reflect team sync and technical planning              | [#102](https://github.com/bounswe/bounswe2025group6/issues/102)                  | [Meeting Notes 7](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-7)                                                                             |
| Scheduled a **Backend Subgroup Meeting** to unblock technical collaboration                 | [#109](https://github.com/bounswe/bounswe2025group6/issues/109)                  | [Meeting Plan for Backend](https://github.com/bounswe/bounswe2025group6/issues/109)                                                                              |
| Researched and documented **Django Basics** and integration context                         | [#116](https://github.com/bounswe/bounswe2025group6/issues/116)                  | [Django Notes](https://github.com/bounswe/bounswe2025group6/wiki/Django-Usage-Guide)                                                                           |
| Created and published **Meeting Notes Week 8** on the wiki                                   | [#121](https://github.com/bounswe/bounswe2025group6/issues/121)                  | [Meeting Notes 8](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-8)                                                                             |
| Uploaded **Weekly Effort** and redrew outdated **UI Mockups**                               | [#122](https://github.com/bounswe/bounswe2025group6/issues/122)                  | [Updated Scenario 1](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-1-%E2%80%90-User-Register) [Updated Scenario 2](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-2-%E2%80%90-Dietitian-Register) [Updated Scenario 3](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-3-%E2%80%90-User-Login) [Updated Scenario 4](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-4-%E2%80%90-User-Deletion) [Updated Scenario 5](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-5-%E2%80%90-Upload-&-Edit-Recipe) [Updated Scenario 6](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-6:-Single-Meal-Planning)  , [Weekly Effort Log](https://github.com/bounswe/bounswe2025group6/wiki/Weekly-Effort-Template) |
| Chose **Project Name and Logo** via discussion and team alignment                                    | [#126](https://github.com/bounswe/bounswe2025group6/issues/126)                 | [Name & Logo Discussion](https://github.com/bounswe/bounswe2025group6/issues/126)                                                                                 |
| Created **Week 12 Meeting Agenda** to guide weekly sync                                              | [#127](https://github.com/bounswe/bounswe2025group6/issues/127)                 | [Meeting Agenda 6](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Agenda-6)                                                                         |
| Created **Milestones and Descriptions** for project tracking                                         | [#133](https://github.com/bounswe/bounswe2025group6/issues/133)                 | [Milestone 1](https://github.com/bounswe/bounswe2025group6/milestone/1) [Milestone 2](https://github.com/bounswe/bounswe2025group6/milestone/2)                                                                                       |
| Wrote **Backend README** for setup, structure, and usage guide                                       | [#141](https://github.com/bounswe/bounswe2025group6/issues/141)                 | [Backend README](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/backend/README.md)                                                                       |
| Refactored **Backend Folder Structure** for scalability and clarity                                  | [#144](https://github.com/bounswe/bounswe2025group6/issues/144)                 | [Backend Folder Refactor PR](https://github.com/bounswe/bounswe2025group6/pull/145)                                                                              |
| Implemented **Swagger/OpenAPI Documentation** in backend                                             | [#146](https://github.com/bounswe/bounswe2025group6/issues/146)                 | [Swagger Docs Setup](https://github.com/bounswe/bounswe2025group6/pull/147)                                                                                      |
| Added **Issue/PR Templates and Branch Naming Guide**                                                | [#148](https://github.com/bounswe/bounswe2025group6/issues/148)                 | [Contributing Guide](https://github.com/bounswe/bounswe2025group6/issues/148)                                                                                       |
| Created **Meeting Notes 10** with detailed discussion recap                                          | [#162](https://github.com/bounswe/bounswe2025group6/issues/162)                 | [Meeting Notes 10](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-10)                                                                           |
| Wrote **Backend Subgroup Meeting Notes 2**                                                           | [#163](https://github.com/bounswe/bounswe2025group6/issues/163)                 | [Backend Meeting Notes 2](https://github.com/bounswe/bounswe2025group6/wiki/Backend-Subgroup-Meeting-Notes-2)                                                             |
| Fixed **CORS Policy Error** in backend API                                                           | [#173](https://github.com/bounswe/bounswe2025group6/issues/173)                 | [CORS Fix PR](https://github.com/bounswe/bounswe2025group6/pull/174)                                                                                              |
| Implemented **JWT Authentication** logic in backend                                                  | [#176](https://github.com/bounswe/bounswe2025group6/issues/176)                 | [JWT Auth PR](https://github.com/bounswe/bounswe2025group6/pull/177)                                                                                              |
| Added **Ingredient Models and Endpoints**                                                            | [#178](https://github.com/bounswe/bounswe2025group6/issues/178)                 | [Ingredients PR](https://github.com/bounswe/bounswe2025group6/pull/179)                                                                                           |
| Extended **Ingredient Endpoints** with additional attributes                                         | [#180](https://github.com/bounswe/bounswe2025group6/issues/180)                 | [Ingredient Update PR](https://github.com/bounswe/bounswe2025group6/pull/181)                                                                                     |
| Developed complete **Recipe Endpoints** including CRUD operations                                    | [#183](https://github.com/bounswe/bounswe2025group6/issues/183)                 | [Recipes PR](https://github.com/bounswe/bounswe2025group6/pull/184)                                                                                               |
| Updated **Create Recipe Params** for clarity and structure                                           | [#195](https://github.com/bounswe/bounswe2025group6/issues/195)                 | [Recipe Params Update PR](https://github.com/bounswe/bounswe2025group6/pull/196)                                                                                  |
| Implemented **Forum Post Endpoints** including creation and retrieval                                | [#197](https://github.com/bounswe/bounswe2025group6/issues/197)                 | [Forum Posts PR](https://github.com/bounswe/bounswe2025group6/pull/213)                                                                                           |
| Implemented **Forum Commenting and Voting Endpoints**                                               | [#198](https://github.com/bounswe/bounswe2025group6/issues/198)                 | [Forum Comments/Voting PR](https://github.com/bounswe/bounswe2025group6/pull/221)                                                                                 |

### Brief Summary of Contributions

Throughout the duration of the project, I have taken an active role not only in backend development but also in laying down the foundational organizational structures that helped our team work efficiently and consistently. At the early stages, I dedicated significant time to researching best practices for issue tracking and documentation. This research involved analyzing different templates and workflows on GitHub as well as consulting team collaboration guides. Based on this, I authored the [Issue Rules](https://github.com/bounswe/bounswe2025group6/wiki/Issue-Rules), [Issue Template](https://github.com/bounswe/bounswe2025group6/wiki/Issue-Template), and [User Scenario Template](https://github.com/bounswe/bounswe2025group6/wiki/User-Scenario-Template). These templates were essential to maintaining uniformity in how we reported bugs, proposed features, and described user stories. To further support smooth collaboration, I created the [Wiki Home Page](https://github.com/bounswe/bounswe2025group6/wiki) along with [Lecture Notes Templates](https://github.com/bounswe/bounswe2025group6/wiki/Lecture-Notes-Template) and [Team Best Practices](https://github.com/bounswe/bounswe2025group6/wiki/Team-Best-Practices) pages. These acted as a centralized knowledge base, allowing new and existing team members to access necessary guidelines and resources quickly. I also tried to provide lecture notes for the team to support team learning and continuity. I created detailed notes (for example the first one: [Lecture Notes 1](https://github.com/bounswe/bounswe2025group6/wiki/Lecture-Notes-1)) which enabled team members who were absent from lectures to catch up effectively and stay aligned with the project’s knowledge base.

On the technical front, I faced several challenging but rewarding tasks. One of the most complex features I tackled was implementing JWT-based authentication. Since JWT involves secure token generation and validation, it was not straightforward to develop a fully functional and secure system. To accomplish this, I immersed myself in extensive research, consulting official documentation, and reviewing multiple tutorials on YouTube and blog posts to understand the best approaches and common pitfalls. This process helped me grasp the intricacies of token expiration, payload protection, and secure key management. I then implemented the authentication system, thoroughly testing it against frontend requests to ensure smooth integration and to address issues such as CORS errors, which initially blocked frontend-backend communication. The resolution of this CORS problem ([PR #174](https://github.com/bounswe/bounswe2025group6/pull/174)) was a key milestone that enabled seamless interaction between the user interface and backend services.

In addition to authentication, I designed, developed, and maintained core API endpoints for managing recipes, ingredients, and forum interactions. The recipe management system was a critical part of our project, involving full CRUD operations to create, retrieve, update, and delete recipes. I carefully built the models, serializers, and views to handle complex relationships between recipes and their ingredients. Initially, I developed the basic [Recipe CRUD API](https://github.com/bounswe/bounswe2025group6/pull/184) and ingredient models ([PR #179](https://github.com/bounswe/bounswe2025group6/pull/179)), which were later extended with nutritional data fields ([PR #181](https://github.com/bounswe/bounswe2025group6/pull/181)). This nutritional extension required additional research on relevant data standards and ensuring our data structures could accommodate future scalability. Each endpoint was rigorously tested for correctness and security.

For the forum functionality, I implemented endpoints to support creating posts, commenting, and voting, which form the backbone of user interaction within the platform. This included designing serializers with appropriate permission checks to maintain data integrity and prevent unauthorized actions. The [Forum Post endpoints](https://github.com/bounswe/bounswe2025group6/pull/213) and the [Forum Commenting and Voting endpoints](https://github.com/bounswe/bounswe2025group6/pull/221) were developed with careful consideration of user experience and backend efficiency. These forum features significantly enriched the platform’s interactivity and community building capabilities.

Beyond feature development, I contributed significantly to improving our project’s backend infrastructure and documentation. Recognizing the importance of clear onboarding for developers, I authored the [Backend README](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/backend/README.md), which outlines setup instructions, architecture overview, and coding guidelines. I also refactored the backend folder structure ([PR #145](https://github.com/bounswe/bounswe2025group6/pull/145)) to improve code organization and maintainability. To make our API more transparent and easier to use, I set up [Swagger/OpenAPI documentation](https://github.com/bounswe/bounswe2025group6/pull/147), which automatically generates interactive documentation based on the codebase.

In addition to my technical contributions, although I was not officially assigned a leadership position, I naturally took on a guiding role within the team. I was often the one leading discussions and facilitating meetings, helping to keep our sessions organized and productive. I consistently motivated the team and encouraged members to persevere through challenging periods. I took initiative in planning extensively, designing technical solutions, and organizing our development pipeline. I directed almost every meeting, setting clear agendas ([example agenda](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Agenda-6)) and ensuring that discussions stayed focused and productive. Through these efforts, I helped the team maintain steady progress and strong cohesion. I also took responsibility for documenting our progress outside of code by preparing detailed weekly [meeting notes](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-7) that summarized decisions, assigned tasks, and tracked challenges.

On the project management side, I played an active role in defining and tracking [milestones](https://github.com/bounswe/bounswe2025group6/issues/133) and facilitated backend subgroup meetings ([Issue #109](https://github.com/bounswe/bounswe2025group6/issues/109)) to coordinate efforts effectively. I was also involved in early stage deliverables, contributing to [requirements gathering](https://github.com/bounswe/bounswe2025group6/wiki/Requirements), drafting [use case diagrams](https://github.com/bounswe/bounswe2025group6/wiki/UML-Use-Case-Diagram), and refining the [concept design](https://github.com/bounswe/bounswe2025group6/wiki/Project-Concept-Design-(Draft)) to ensure a shared understanding of project goals and scope.

Overall, my contributions span a wide range of tasks from technical implementation and troubleshooting to documentation, team motivation, and leadership, each vital to the successful delivery of our project.

</details>


<details>
<summary>Cem Sarpkaya (Backend)</summary>

| Contributions                                                                      | Related Issue    | Artifact Reference                                                                                                     |
|------------------------------------------------------------------------------------|------------------|--------------------------------------------------------------------------------------------------------------------|
| Reorganized requirements to be more consistent and concise                             |               | [commit](https://github.com/bounswe/bounswe2025group6/wiki/Requirements/d183bbbc5d1f332388a4f20d1096a70e33f0ea1f)                        |
| Wrote sequence diagrams for Login, Register, Rate a recipe                                       | [#100](https://github.com/bounswe/bounswe2025group6/issues/100)         | [see the revision history](https://github.com/bounswe/bounswe2025group6/wiki/UML-Sequence-Diagram)                   |
| Created the Meeting Notes template                      | [#31](https://github.com/bounswe/bounswe2025group6/issues/31)               | [template] (https://github.com/bounswe/bounswe2025group6/wiki/Meeting-notes-template)                                                                                                               |
| Committed the initial backend code, set up the environment | |  [PR #125](https://github.com/bounswe/bounswe2025group6/pull/125) |
| Set up the deployment configuration, and established initial deployment | [#206](https://github.com/bounswe/bounswe2025group6/issues/206) | [PR #214] (https://github.com/bounswe/bounswe2025group6/pull/214) |
| Wrote a guide on how to deploy | | [readme.md](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/README.md) |
| Updated deployment configuration according to the development status, connected several frontend variables to the remote server (via an environment variable) | | [PR #214](https://github.com/bounswe/bounswe2025group6/pull/214) |
| Researched Wikidata, and wrote some suggestions we can implement as API endpoints | [#212](https://github.com/bounswe/bounswe2025group6/issues/212) | [wiki](https://github.com/bounswe/bounswe2025group6/wiki/API-Suggestions)
| Wrote the endpoint `/ingredients/wikidata/retrieve-by-name` | [#312](https://github.com/bounswe/bounswe2025group6/issues/312) | [PR #331](https://github.com/bounswe/bounswe2025group6/pull/331) |
| Finalized deployment configuration | | [PR #318](https://github.com/bounswe/bounswe2025group6/pull/318), [PR #329](https://github.com/bounswe/bounswe2025group6/pull/329)


### Other contributions

Other than above software and documentation contributions, I have tried to help my team at whatever problem they had, as much as possible. These include but are not limited to; docker problems, runtime errors, django configuration, frontend-backend connection, which endpoints to prioritize for the milestone, etc. We always made sure that everyone could continue developing as smoothly as possible, and everything was working the same on everyone's devices.
</details>

<details>
<summary>Özgür Savaşçıoğlu (Backend)</summary>

| Contributions                                                                      | Related Issue    | Artifact Reference                                                                                                       |
|------------------------------------------------------------------------------------|------------------|----------------------------------------------------------------------------------------------------------------------|
| Create personal wiki page template                              | [#6](https://github.com/bounswe/bounswe2025group6/issues/6)           | [Personal wiki page template](https://github.com/bounswe/bounswe2025group6/wiki/Personal-wiki-page-template)               |
| Introduced myself on Wiki by creating a detailed personal wiki page                                            | [#10](https://github.com/bounswe/bounswe2025group6/issues/10)           | [Personal wiki page](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-2](https://github.com/bounswe/bounswe2025group6/wiki/%C3%96zg%C3%BCr-Sava%C5%9F%C3%A7%C4%B1o%C4%9Flu))                     |
| Add the notes of meeting 2                                              | [#44](https://github.com/bounswe/bounswe2025group6/issues/44)           | [Notes of meeting 2](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-2)                     |
| Create the First Draft of the Functional Requirements with Seyit and Cem                                        | [#45](https://github.com/bounswe/bounswe2025group6/issues/45)           | [Requirements wiki page](https://github.com/bounswe/bounswe2025group6/wiki/Requirements)                     |
| Create the First Draft of the User Requirements  and Update it Based on the Team Feedback                                       | [#46](https://github.com/bounswe/bounswe2025group6/issues/46)      [#71](https://github.com/bounswe/bounswe2025group6/issues/71)     | [Requirements wiki page](https://github.com/bounswe/bounswe2025group6/wiki/Requirements)                     |
| Document Lecture Notes 4                                         | [#82](https://github.com/bounswe/bounswe2025group6/issues/82)           | [Lecture notes 4](https://github.com/bounswe/bounswe2025group6/wiki/Lecture-Notes-4)                     |
| Update User Requirements Based on Elicitation Feedback                                       | [#83](https://github.com/bounswe/bounswe2025group6/issues/83)           | [Requirements wiki page](https://github.com/bounswe/bounswe2025group6/wiki/Requirements)                     |
| Reflect the User Requirements in a UML Class Diagram Draft | [#90](https://github.com/bounswe/bounswe2025group6/issues/90)           | [UML Class Diagram wiki page](https://github.com/bounswe/bounswe2025group6/wiki/UML-Class-Diagram)                     |
| Create a user scenario: Adding Nutrition Tips to the Q&A section | [#92](https://github.com/bounswe/bounswe2025group6/issues/92)           | [Scenario 16: Adding Nutrition Tips to the Q&A section](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-16:-Adding-Nutrition-Tips-to-the-Q&A-section)                     |
| Create a user scenario: Adding Nutrition Tips to the Q&A section | [#92](https://github.com/bounswe/bounswe2025group6/issues/92)           | [Scenario 16: Adding Nutrition Tips to the Q&A section](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-16:-Adding-Nutrition-Tips-to-the-Q&A-section)                     |
| Add the notes of meeting 7                                              | [#106](https://github.com/bounswe/bounswe2025group6/issues/106)           | [Notes of meeting 7](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-7)                     |
| Research and document MySQL usage | [#113](https://github.com/bounswe/bounswe2025group6/issues/113)           | [MySQL Usage Guide](https://github.com/bounswe/bounswe2025group6/wiki/MySQL-Usage-Guide)                     |
|  Update the user requirements based on the feedback shared in the course Moodle page | [#114](https://github.com/bounswe/bounswe2025group6/issues/114)           | [Requirements wiki page](https://github.com/bounswe/bounswe2025group6/wiki/Requirements)                      |
| Update the Class Diagram Based on the Sequence Diagram Feedback | [#119](https://github.com/bounswe/bounswe2025group6/issues/119)           | [UML Class Diagram wiki page](https://github.com/bounswe/bounswe2025group6/wiki/UML-Class-Diagram)  |
| Initialize Backend with other members of the Backend Team | [#129](https://github.com/bounswe/bounswe2025group6/issues/129)           | [UML Class Diagram wiki page](https://github.com/bounswe/bounswe2025group6/wiki/UML-Class-Diagram)  |
| Configure Docker for and MySQL and set up MySQL Database in Docker | [#130](https://github.com/bounswe/bounswe2025group6/issues/130)           | [Initialize Backend PR](https://github.com/bounswe/bounswe2025group6/pull/128)    |
| Added .gitignore file |           | [Gitignore added PR](https://github.com/bounswe/bounswe2025group6/pull/132)    |
| Configure Docker for and MySQL and set up MySQL Database in Docker | [#130](https://github.com/bounswe/bounswe2025group6/issues/130)           | [Initialize Backend PR](https://github.com/bounswe/bounswe2025group6/pull/128)    |
| Database is migrated and connected to AWS and Register API Endpoint Added| [#130](https://github.com/bounswe/bounswe2025group6/issues/130)     [#131](https://github.com/bounswe/bounswe2025group6/issues/131)       | [Related PR](https://github.com/bounswe/bounswe2025group6/pull/135)    |
| Dietitian Registration and Email Verification to User Register Endpoints Added| [#153](https://github.com/bounswe/bounswe2025group6/issues/153)           | [User and Dietitian Registration and Email Verification PR](https://github.com/bounswe/bounswe2025group6/pull/154)  `POST /api/register/` `POST /api/verify-email/{uidb64 }/{token}/` |
| Implement Email-Based Login with Token Authentication and Active User Check | [#164](https://github.com/bounswe/bounswe2025group6/issues/164)           | [Added Email-Based Login Endpoint PR](https://github.com/bounswe/bounswe2025group6/pull/165)   `POST /api/login/`  |
| Logout API Endpoint Implemented | [#167](https://github.com/bounswe/bounswe2025group6/issues/167)           | [Logout API Endpoint PR](https://github.com/bounswe/bounswe2025group6/pull/168)    `POST /api/logout/` |
| Implemented Two Versions of Password Reset: Email Link & 6-Digit Code | [#170](https://github.com/bounswe/bounswe2025group6/issues/170)           | [Password Reset PR](https://github.com/bounswe/bounswe2025group6/pull/171)   `POST /api/request-password-reset-code/` `POST /api/verify-reset-code/` `POST /api/forgot-password/` `POST /api/password-reset/{uidb64 }/{token}/`|
| Implemented Two Versions of Password Reset: Email Link & 6-Digit Code | [#170](https://github.com/bounswe/bounswe2025group6/issues/170)           | [Password Reset PR](https://github.com/bounswe/bounswe2025group6/pull/171)    |
| Migrated Database to Local and Decommissioned AWS Database | [#175](https://github.com/bounswe/bounswe2025group6/issues/175)           |    |
| Refactored "Forgot Password" Workflow into Three-Step Process| [#208](https://github.com/bounswe/bounswe2025group6/issues/208)           | [Forgot Password Revision PR](https://github.com/bounswe/bounswe2025group6/pull/209)  `POST /api/reset-password/`  |
| Created RegisteredUserViewSet and the Generic Endpoints and Bookmark and Follow/Unfollow Endpoints | [#222](https://github.com/bounswe/bounswe2025group6/issues/222)     [#223](https://github.com/bounswe/bounswe2025group6/issues/223)       | [User Profile Endpoints PR](https://github.com/bounswe/bounswe2025group6/pull/224)  `GET /api/users/` `POST /api/users/` `GET/api/users/{id}/` `PUT/api/users/{id}/` `PATCH /api/users/{id}/` `DELETE /api/users/{id}/` `GET /api/users/get_user_id/` `POST /api/users/follow/` `POST /api/users/bookmark_recipe/`  |
| Implemented Customized RecipeRatingViewSet and Recipe Ratings API Endpoints | [#230](https://github.com/bounswe/bounswe2025group6/issues/230)  [#231](https://github.com/bounswe/bounswe2025group6/issues/231)    | [Recipe Ratings API Endpoints Implementation PR](https://github.com/bounswe/bounswe2025group6/pull/232)  `POST /api/users/rate_recipe/` `POST /api/recipe-ratings/` `GET /api/recipe-ratings/` `GET /api/recipe-ratings/{id}/` `PUT /recipe-ratings/{id}/` `PATCH /recipe-ratings/{id}/` `DELETE /recipe-ratings/{id}/` |
| Integrated Wikidata API and Fix Recipe Rating Systems Inconsistencies | [#238](https://github.com/bounswe/bounswe2025group6/issues/238)   [#239](https://github.com/bounswe/bounswe2025group6/issues/239)          | [Relevant PR](https://github.com/bounswe/bounswe2025group6/pull/240)   |
| Add Swagger Tags, Enhance Login Response, and Fix Recipe Update Bug | [#250](https://github.com/bounswe/bounswe2025group6/issues/250)          | [Relevant PR](https://github.com/bounswe/bounswe2025group6/pull/251) [Our swagger page](http://95.179.161.59:8000/swagger/)  |
| Refactor Wikidata Integration to Improve Performance and Add New Features  | [#263](https://github.com/bounswe/bounswe2025group6/issues/263)          | [Relevant PR](https://github.com/bounswe/bounswe2025group6/pull/264) `WikidataInfo model` `WikidataViewSet` `WikidataInfoSerializer` `GET /ingredients/wikidata/list-with-wikidata` `GET /ingredients/wikidata/retrieve-with-wikidata` [Wikidata documentation](https://github.com/bounswe/bounswe2025group6/tree/main/practice-app/backend/docs/wikidata%20documentations)|
| Extended WikidataViewSet and Model for Future Endpoint Support   | [#281](https://github.com/bounswe/bounswe2025group6/issues/281)          | [Relevant PR](https://github.com/bounswe/bounswe2025group6/pull/282)|
| ADdd External API Endpoints For Each Member: Guided other team members to utilize wikidata integration and reviewed all of the relevant PRs   | [#212](https://github.com/bounswe/bounswe2025group6/issues/212)          | [1](https://github.com/bounswe/bounswe2025group6/pull/284) [2](https://github.com/bounswe/bounswe2025group6/pull/289) [3](https://github.com/bounswe/bounswe2025group6/pull/294) [4](https://github.com/bounswe/bounswe2025group6/pull/297) [5](https://github.com/bounswe/bounswe2025group6/pull/299) [6](https://github.com/bounswe/bounswe2025group6/pull/301) [7](https://github.com/bounswe/bounswe2025group6/pull/303) [8](https://github.com/bounswe/bounswe2025group6/pull/331)|
| Participated in **issue commenting, PR reviewing, and coordination discussions**                   | Continuous| [Issue Activity](https://github.com/bounswe/bounswe2025group6/issues?q=commenter%3AOzgurSavascioglu)   

### Brief Summary of Contributions
Throughout the development cycle of the project, I have contributed extensively to  **requirements**, **uml class diagrams** and the **backend development** phases, while also actively supporting documentation, coordination, and system integration efforts within our team.

In the initial stages, I created a [template for personal wiki pages](https://github.com/bounswe/bounswe2025group6/wiki/Personal-wiki-page-template) to ensure consistent team member introductions and then published my own [detailed personal wiki page](https://github.com/bounswe/bounswe2025group6/wiki/%C3%96zg%C3%BCr-Sava%C5%9F%C3%A7%C4%B1o%C4%9Flu). I documented [meeting notes](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-2) for our 2nd and 7th team meetings to facilitate transparency and coordination.

I co-authored the [first drafts of both the functional and user requirements](https://github.com/bounswe/bounswe2025group6/wiki/Requirements), collaborating closely with other team members. I regularly updated the requirements document based on feedback collected through team discussions and Moodle, helping us converge on well-defined goals. Additionally, I visualized the requirements into a UML Class Diagram and iteratively updated it in response to feedback derived from sequence diagrams and elicitation activities. I also created a [user scenario](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-16:-Adding-Nutrition-Tips-to-the-Q&A-section) demonstrating how users might add nutrition tips to our Q&A section.

In terms of **backend development**, I played a key role in the initialization and configuration of our server-side environment. This included configuring Docker and setting up the MySQL database container, integrating it with AWS initially, and later migrating it to a local setup for better performance and cost control. I also contributed to the `.gitignore` configuration and led the initial backend setup alongside other team members.

I implemented several essential API endpoints. These include user and dietitian registration (`POST /api/register/`), email verification workflows (`POST /api/verify-email/{uidb64}/{token}/`), and a secure, email-based login system (`POST /api/login/`). I also developed a logout endpoint (`POST /api/logout/`) and implemented two mechanisms for password reset—via email link and a 6-digit code—later refactoring this into a unified, three-step workflow for simplicity (`POST /api/reset-password/`).

Beyond authentication, I created comprehensive user management endpoints through a custom `RegisteredUserViewSet`. These included CRUD operations for user profiles, as well as social features like following/unfollowing other users and bookmarking recipes. I developed a complete ratings system for recipes with customized logic using a `RecipeRatingViewSet`, exposing endpoints for creating, retrieving, updating, and deleting ratings.

Lastly, I integrated external services such as the Wikidata API and worked on fixing inconsistencies in the recipe rating system. This involved both backend logic refinement and API integration to enrich our system with external knowledge and ensure better user experience and data integrity.                                                             |

</details>

<details>
<summary>Ahmet Hacıoğlu (Frontend)</summary>

| Contributions                                                                                           | Related Issue     | Artifact Reference                                                                                                                                         |
|----------------------------------------------------------------------------------------------------------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Built RecipeDetail & RecipeDiscovery pages                                                               | #201              | [RecipeDetailPage.jsx](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/pages/recipes/RecipeDetailPage.jsx)              |
| Connected frontend to `/recipes/` & `/recipes/{id}/` endpoints                                           | #201              | [recipeService.js](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/services/recipeService.js#L20-L40)                    |
| Implemented ingredient filtering using Wikidata label                                                    | #302              | [#303 PR](https://github.com/bounswe/bounswe2025group6/pull/303)                                                                                           |
| Fixed vote count and interaction issues in post & comment structures in community forum                  | #225              | [#266 PR](https://github.com/bounswe/bounswe2025group6/pull/266)                                                                                           |
| Replaced user IDs with usernames in forum UI components                                                  | #245              | [#246 PR](https://github.com/bounswe/bounswe2025group6/pull/246)                                                                                           |
| Developed community forum pages including list, detail, and create views                                | #225              | [#235 PR](https://github.com/bounswe/bounswe2025group6/pull/235)                                                                                           |
| Bug fix on Forgot Password page UI                                                                       | —                 | [#205 PR](https://github.com/bounswe/bounswe2025group6/pull/205)                                                                                           |
| Implemented authentication system for login and register flows                                           | #200              | [#203 PR](https://github.com/bounswe/bounswe2025group6/pull/203)                                                                                           |
| Finalized UI refactors and organized shared component styling                                            | #328              | [#194 PR](https://github.com/bounswe/bounswe2025group6/pull/194)                                                                                           |
| Initialized frontend project and layout                                                                  | #323, #322, #321  | [#193 PR](https://github.com/bounswe/bounswe2025group6/pull/193)                                                                                           |
| Built reusable components: `IngredientList`, `RatingStars`, `NutritionGrid`, `Stepper`, `Card`, etc.    | —                 | [#192 PR](https://github.com/bounswe/bounswe2025group6/pull/192)                                                                                           |
| Implemented client-side API service layer for auth, profile, planner, and recipes                        | #327              | [#190 PR](https://github.com/bounswe/bounswe2025group6/pull/190)                                                                                           |
| Refactored app structure, context providers, and routing configuration                                   | #326              | [#189 PR](https://github.com/bounswe/bounswe2025group6/pull/189)                                                                                           |
| Built interactive shopping list generation page                                                          | #325              | [#188 PR](https://github.com/bounswe/bounswe2025group6/pull/188)                                                                                           |
| Developed weekly meal planner with plan saving and budget monitoring                                     | #325              | [#187 PR](https://github.com/bounswe/bounswe2025group6/pull/187)                                                                                           |
| Developed post listing, post detail, comment section, and create post features for community module      | #321              | [#186 PR](https://github.com/bounswe/bounswe2025group6/pull/186)                                                                                           |
| Implemented initial recipe pages and reusable UI components                                              | #323, #322        | [#185 PR](https://github.com/bounswe/bounswe2025group6/pull/185)                                                                                           |
| Applied initial global Tailwind-based theming across the app                                             | #150              | [#160 PR](https://github.com/bounswe/bounswe2025group6/pull/160)                                                                                           |
| Setup basic frontend project scaffolding and layout                                                      | #150              | [#140 PR](https://github.com/bounswe/bounswe2025group6/pull/140)                                                                                           |

### Brief Summary of Contributions

Throughout the semester, I took an active and multifaceted role in the development of our project, particularly focusing on frontend architecture, UI/UX design, API integration, and collaborative coordination. With prior experience in React, I began contributing from the very first week by designing and implementing the initial frontend structure even before backend endpoints were ready. This early groundwork included routing, theming, reusable components, and scaffolding core pages such as recipes, planner, community, and profile.

Once the backend APIs were available, I connected various modules to functional endpoints, particularly focusing on the Recipe API, Forum Post and Comment System, and Authentication Flow. I implemented features such as viewing and filtering recipes, interacting with the community forum (posts, comments, votes), and user login/register—all with attention to clean UI and responsive layouts.

In addition to the frontend, I also contributed to a backend task. I implemented a small backend endpoint that integrates an external API for ingredient filtering via Wikidata labels. 

Later in the project, I continued supporting live system enhancement by testing functionalities from a user’s perspective—e.g., discovering mismatched images returned by the Wikipedia API—and providing feedback or quick patches when needed. I also interacted with the community module by voting, posting, and commenting to ensure everything worked as expected after deployment.

Beyond development, I significantly improved my GitHub fluency during this project. I learned how to use Git branches, pull requests, issue tracking, and the Scrum board more effectively. This allowed me to plan my work more systematically, track team progress, and contribute to overall project organization.

Thanks to my frontend development experience (1.5+ years), I also supported the team in CSS styling decisions, theme consistency. I regularly reviewed PRs from other teammates and helped maintain a unified visual identity across the platform.

</details>

<details>
<summary>Ahmet Selçuk Ersoy (Frontend)</summary>

| Contributions                                                         | Related Issue/PR | Artifact Reference                                                                                                                                                   |
|-----------------------------------------------------------------------|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Introduced personal profile on wiki                                   | [#12](https://github.com/bounswe/bounswe2025group6/issues/12)              | [Wiki: Ahmet Selçuk Ersoy](https://github.com/bounswe/bounswe2025group6/wiki/Ahmet-Selçuk-Ersoy)                                                             |
| Set up Scrum Board for issue tracking                                 | [#18](https://github.com/bounswe/bounswe2025group6/issues/18)              | [Scrum Board](https://github.com/orgs/bounswe/projects/85)                                                                                                   |
| Created meeting agenda template                                       | [#48](https://github.com/bounswe/bounswe2025group6/issues/48)              | [Meeting Agenda Template](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Agenda-Template)                                                         |
| Documented Non‐Functional Requirements                                | [#49](https://github.com/bounswe/bounswe2025group6/issues/49)              | [Non-Functional Requirements](https://github.com/bounswe/bounswe2025group6/wiki/Requirements#2-non-functional-requirements)                                                 |
| Updated project pages naming conventions                             | [#59](https://github.com/bounswe/bounswe2025group6/issues/59)              | [Project Tracker](https://github.com/orgs/bounswe/projects/85/views/1) [Team Dashboard](https://github.com/orgs/bounswe/projects/85/views/2) [Team Items](https://github.com/orgs/bounswe/projects/85/views/3) [Roadmap](https://github.com/orgs/bounswe/projects/85/views/4)                                                                            |
| Documented Meeting Notes 5                                            | [#84](https://github.com/bounswe/bounswe2025group6/issues/84)              | [Meeting Notes 5](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-5)                                                                         |
| Created User Scenario 18                                              | [#94](https://github.com/bounswe/bounswe2025group6/issues/94)              | [User Scenario 18](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-18-%E2%80%90-User-Follows-Unfollows-Users)                                                                                              |
| Proposed label consolidation to Scrum Board only                      | [#95](https://github.com/bounswe/bounswe2025group6/issues/95)              | [Proposal: Label consolidation](https://github.com/bounswe/bounswe2025group6/issues/95)                                                                                                |
| Created UML Sequence Diagram                                          | [#98](https://github.com/bounswe/bounswe2025group6/issues/98)              | [Like A Recipe-Follow A User-Delete A Recipe Comment](https://github.com/bounswe/bounswe2025group6/wiki/UML-Sequence-Diagram)                                                                                                |
| Scheduled Frontend subgroup meeting                                   | [#111](https://github.com/bounswe/bounswe2025group6/issues/111)             | [Subgroup Meeting Issue](https://github.com/bounswe/bounswe2025group6/issues/111)                                                                                              |
| Documented Meeting Notes 9                                            | [#134](https://github.com/bounswe/bounswe2025group6/issues/134)             | [Meeting Notes 9](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-9)                                                                         |
| Added weekly effort field to personal profile                         | [#151](https://github.com/bounswe/bounswe2025group6/issues/151)             | [Wiki: Weekly Effort](https://github.com/bounswe/bounswe2025group6/wiki/Ahmet-Sel%C3%A7uk-Ersoy#-weekly-progress)                                                                                              |
| Consumed Ingredients API in frontend                                  | [#199](https://github.com/bounswe/bounswe2025group6/issues/199)             | [IngredientsPage.jsx](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/pages/ingredients/IngredientsPage.jsx#L1-L100)<br/>[ingredientService.js](https://github.com/bounswe/bounswe2025group6/blob/main/practice-app/frontend/src/services/ingredientService.js#L1-L53) |
| Created Milestone Report template                                     | [#226](https://github.com/bounswe/bounswe2025group6/issues/226)             | [Milestone Report Template](https://github.com/bounswe/bounswe2025group6/wiki/PA-Milestone-Group6-Template)                                                                                              |
| Connected ingredients endpoints & improved dashboard/upload UI        | [PR #229](https://github.com/bounswe/bounswe2025group6/pull/229)          | [Ingredient Endpoints PR #229](https://github.com/bounswe/bounswe2025group6/pull/229)                                                                                             |
| Enhanced Ingredients Page UI & functionality                          | [PR #233](https://github.com/bounswe/bounswe2025group6/pull/233)          | [PR #233](https://github.com/bounswe/bounswe2025group6/pull/233)                                                                                             |
| Implemented Post Recipe endpoint                                | [#241](https://github.com/bounswe/bounswe2025group6/issues/241)   | [Post Recipe Endpoint Issue](https://github.com/bounswe/bounswe2025group6/issues/241)                           |
| Implemented Post Recipe endpoint in UI                                | [PR #242](https://github.com/bounswe/bounswe2025group6/pull/242)   | [Post Recipe Endpoint PR](https://github.com/bounswe/bounswe2025group6/pull/242)                           |
| Improved community and dashboard                                | [#257](https://github.com/bounswe/bounswe2025group6/issues/257)             | [Community Page & Dashboard Issue](https://github.com/bounswe/bounswe2025group6/issues/257)                                                                                              |
| Improved community pages & dashboard UI                                     | [PR #258](https://github.com/bounswe/bounswe2025group6/pull/258)          | [Community & Dashboard PR](https://github.com/bounswe/bounswe2025group6/pull/258)                                                                                              |
| UI improvements & secure password detection                           | [#287](https://github.com/bounswe/bounswe2025group6/issues/287)             | [Secure Password & UI Improvements Issue](https://github.com/bounswe/bounswe2025group6/issues/287)                                                                                              |
| Added ingredient image endpoint & UI fixes                            | [PR #289](https://github.com/bounswe/bounswe2025group6/pull/289)          | [Ingredient Image Endpoint PR](https://github.com/bounswe/bounswe2025group6/pull/289)                                                                                              |

</details>



<details>
<summary>Bahadır Demirel (Frontend)</summary>

| Contributions                                                                 | Related Issue                                                                 | Artifact Reference |
|-------------------------------------------------------------------------------|--------------------------------------------------------------------------------|--------------------|
| Introduction in the Wiki ("Introduce Yourself")                              | [#14](https://github.com/bounswe/bounswe2025group6/issues/14)                  | [Bahadir Demirel Personal Wiki Page](https://github.com/bounswe/bounswe2025group6/wiki/Bahad%C4%B1r-Demirel) |
| Delete Weekly Progress From Personal Wiki Page                                | [#41](https://github.com/bounswe/bounswe2025group6/issues/41)                  | [Bahadir Demirel Personal Wiki Page](https://github.com/bounswe/bounswe2025group6/wiki/Bahad%C4%B1r-Demirel) |
| Create the First Draft of the Elicitation Questions                          | [#64](https://github.com/bounswe/bounswe2025group6/issues/64)                  | [Elicitation Questions Final Form](https://github.com/bounswe/bounswe2025group6/wiki/Elicitation-Questions-&-Answers) |
| Arrange an Appointment with TA for Elicitation Questions                     | [#72](https://github.com/bounswe/bounswe2025group6/issues/72)                  | [Arrange an Appointment with TA for Elicitation Questions](https://github.com/bounswe/bounswe2025group6/issues/72) |
| Poll for Meeting with TA                                                     | [#76](https://github.com/bounswe/bounswe2025group6/issues/76)                  | [Poll Result Page](https://www.when2meet.com/?29331277-jwmBv) |
| Create the Scenario 14                                                       | [#85](https://github.com/bounswe/bounswe2025group6/issues/85)                  | [Scenario 14: Rate and Comment the Recipe by User](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-14:-Rate-and-Comment-the-Recipe-by-User) |
| Arrange Appointments for Diagram Draft                                       | [#87](https://github.com/bounswe/bounswe2025group6/issues/87)                  | [UML Class Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Class-Diagram) |
| Reflecting the System Requirements in a UML Class Diagram                    | [#88](https://github.com/bounswe/bounswe2025group6/issues/88)                  | [UML Class Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Class-Diagram) |
| Update Class Diagram                                                         | [#104](https://github.com/bounswe/bounswe2025group6/issues/104)                | [UML Class Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Class-Diagram) |
| Revise Class Diagram                                                         | [#118](https://github.com/bounswe/bounswe2025group6/issues/118)                | [UML Class Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Class-Diagram) |
| FRONTEND: Connect to Backend Recipe Endpoints Using Documented API           | [#201](https://github.com/bounswe/bounswe2025group6/issues/201)                | [PR237](https://github.com/bounswe/bounswe2025group6/pull/237) [PR243](https://github.com/bounswe/bounswe2025group6/pull/243) |
| Add Meeting Notes 11                                                         | [#204](https://github.com/bounswe/bounswe2025group6/issues/204)                | [Meeting Notes 11](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-11) |
| Update Weekly Progress                                                       | [#115](https://github.com/bounswe/bounswe2025group6/issues/115)                | [Bahadir Demirel Personal Wiki Page](https://github.com/bounswe/bounswe2025group6/wiki/Bahad%C4%B1r-Demirel) |
| Fetch Recipe List                                                            | [#236](https://github.com/bounswe/bounswe2025group6/issues/236)                | [PR237](https://github.com/bounswe/bounswe2025group6/pull/237) |
| Update Recipe Detail Page                                                    | [#244](https://github.com/bounswe/bounswe2025group6/issues/244)                | [PR254](https://github.com/bounswe/bounswe2025group6/pull/254) |
| FRONTEND: Style FrontEnd Pages: RecipeDetailPage, RecipeDiscoveryPage, navbar, footer, ProfilePage | [#259](https://github.com/bounswe/bounswe2025group6/issues/259)                | [PR261](https://github.com/bounswe/bounswe2025group6/pull/261) [PR271](https://github.com/bounswe/bounswe2025group6/pull/271) [PR274](https://github.com/bounswe/bounswe2025group6/pull/274) [PR280](https://github.com/bounswe/bounswe2025group6/pull/280) [PR291](https://github.com/bounswe/bounswe2025group6/pull/291) |
| BACKEND: Implement an endpoint with external API                             | [#300](https://github.com/bounswe/bounswe2025group6/issues/300)                | [PR301](https://github.com/bounswe/bounswe2025group6/pull/301) |
| FRONTEND: Fix Css Issues                                                     | [#313](https://github.com/bounswe/bounswe2025group6/issues/313)                | [PR314](https://github.com/bounswe/bounswe2025group6/pull/314) |
| FRONTEND: Unit tests for RecipeDetailPage                                    | [#319](https://github.com/bounswe/bounswe2025group6/issues/319)                | [PR320](https://github.com/bounswe/bounswe2025group6/pull/320) |
| Milestone Report Contribution                                                | [#333](https://github.com/bounswe/bounswe2025group6/issues/333)                | [Milestone Report](https://github.com/bounswe/bounswe2025group6/wiki/PA-Milestone-Group6-Template) |

### Brief Summary of Contributions

Throughout the semester, I actively contributed to both the documentation and implementation phases of our project. In the early stages, I focused on organizational tasks such as updating the wiki, participating in meeting arrangements, and drafting elicitation questions and scenarios. I also took part in modeling efforts by designing and updating the UML Class Diagram based on evolving requirements. Additionally, I reviewed and provided feedback on my teammates’ work to support collaboration and maintain consistency across project deliverables.

Prior to this project, I had used GitHub in a much simpler way, mainly for backing up assignments in my private repositories. However, this project significantly improved my GitHub skills. I learned the importance and workflow of using branches, and I discovered how useful features like the wiki, issues, and scrum board are for effective project management. By tracking my own issues and deadlines in the Issues section, I was able to organize my tasks more efficiently. The Scrum Board gave me a clear overview of the entire team’s workflow and progress, while the wiki served as a detailed, centralized knowledge base for both the project and team members, which proved invaluable throughout development.

As the project progressed into development, I dedicated significant time to learning React and applied this knowledge by implementing and styling several key frontend pages, including the Recipe Detail, Recipe Discovery, and Profile pages, along with shared components such as the navbar and footer. In addition to implementing functionality, I placed strong emphasis on UI/UX design — selecting a color scheme aligned with our logo and aiming for a clean, consistent, and user-friendly layout. My goal was to design an intuitive interface that improves usability and clarity. Thanks to my 1.5 years of prior frontend development experience, I was able to make informed design decisions and implement them effectively. I also integrated the frontend with the Recipe API and contributed to unit testing to ensure stable functionality. Furthermore, I supported my teammates by providing guidance and feedback on CSS styling, helping to maintain a consistent visual language across the application.

On the backend side, I implemented an endpoint that integrates an external API and supported the team by reviewing others’ work and providing feedback across various issues. During the development phase, I also created an SQL query file to populate the database with recipe data and uploaded it to the project repository. To efficiently generate realistic and diverse recipe entries, I utilized AI-based tools, which significantly accelerated the data generation process. After the project was deployed, I continued to contribute by manually uploading recipes to the live system. Since the application fetches recipe images dynamically using the Wikipedia API, I encountered some issues with image mismatches — for example, when I uploaded a recipe for menemen, the image returned was of Menemen district's city square instead of the actual dish. To both provide valuable content for the live site and identify potential bugs, I actively engaged with the Community section: I tested its functionalities by voting on other users’ posts, leaving comments, and creating my own post. This hands-on interaction allowed me to validate user-facing features and support overall system quality.

Overall, my contributions covered documentation, frontend and backend development, API integration, unit testing, and team coordination. I supported the early planning stages with wiki edits, meeting organization, and UML diagrams. Later, I focused on frontend development—using my 1.5 years of experience to design a clean, user-friendly UI with consistent styling, and also helped teammates with CSS. On the backend, I implemented an external API endpoint and created an SQL script to populate the recipe database using AI-generated content. After deployment, I added new recipes, tested features like image rendering via the Wikipedia API, and engaged with the community section by commenting, voting, and posting to ensure both data quality and functional correctness. Moreover, my enhanced use of GitHub throughout the project, including effective branch management and leveraging collaboration tools like the wiki and scrum board, greatly improved both my workflow and the team's coordination.

</details>

<details>
<summary>Muhammed Ekinci (Frontend)</summary>

| Contributions                                                                                                   | Related Issue&nbsp;/ PR | Artifact Reference |
|-----------------------------------------------------------------------------------------------------------------|-------------------------|--------------------|
| Wrote **self-introduction** on the team wiki                                                                     | [#16](https://github.com/bounswe/bounswe2025group6/issues/16) | [Personal Wiki Page](https://github.com/bounswe/bounswe2025group6/wiki/Muhammed-Ekinci) |
| Maintained **Wiki sidebar & navigation**                                                                         | [#23](https://github.com/bounswe/bounswe2025group6/issues/23) | Wiki sidebar update commit |
| Updated **root README** and repo docs                                                                            | [#32](https://github.com/bounswe/bounswe2025group6/pull/32)<br>[#40](https://github.com/bounswe/bounswe2025group6/pull/40) | [Update Readme PR:40 ](https://github.com/bounswe/bounswe2025group6/pull/40) |
| Contributed to **Non-Functional Requirements** section                                                           | [#50](https://github.com/bounswe/bounswe2025group6/issues/50) | [Requirements](https://github.com/bounswe/bounswe2025group6/wiki/Requirements) |
| Authored **Meeting agendas / notes** (Meetings 3, 5, Customer TA, etc.)                                          | [#55](https://github.com/bounswe/bounswe2025group6/issues/55) [#68](https://github.com/bounswe/bounswe2025group6/issues/68) [#78](https://github.com/bounswe/bounswe2025group6/issues/78) | [wiki/ Meeting Notes](https://github.com/bounswe/bounswe2025group6/wiki) |
| Filled **Glossary** & scenario mock-ups                                                                          | [#63](https://github.com/bounswe/bounswe2025group6/issues/63)<br>[#91](https://github.com/bounswe/bounswe2025group6/issues/91) | [Requirements](https://github.com/bounswe/bounswe2025group6/wiki/Requirements) |
| Create a user Scenario| I have not opened issue :/ sry| [User Scenario #15](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-15-%E2%80%90-Bookmark-a-Meal-and-Access-it-in-Profile-Page)
| Drew **UML Class Diagram** and linked relations                                                                  | [#86](https://github.com/bounswe/bounswe2025group6/issues/86)<br>[#89](https://github.com/bounswe/bounswe2025group6/issues/89) | [Class Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Class-Diagram) |
| Logged **Weekly Efforts** & personal wiki refresh                                                                | [#122](https://github.com/bounswe/bounswe2025group6/issues/122)<br>[#124](https://github.com/bounswe/bounswe2025group6/issues/124) | [Personal Page / Efforts page](https://github.com/bounswe/bounswe2025group6/wiki/Muhammed-Ekinci) |
| Implemented **Forgot-Password (link + 6-digit code) workflow**<br> Fixed Forgot Password                       | [#227](https://github.com/bounswe/bounswe2025group6/pull/227) | `[Forgot Password PR:228](https://github.com/bounswe/bounswe2025group6/pull/228)                             | [#228](https://github.com/bounswe/bounswe2025group6/pull/228) | PR #228 |
| **General UI / codebase fixations** (multiple passes)                                                            | [#248](https://github.com/bounswe/bounswe2025group6/pull/248)<br>[#252](https://github.com/bounswe/bounswe2025group6/pull/252) | [General UI PR #252](https://github.com/bounswe/bounswe2025group6/pull/252) |
| Added **Frontend Meeting Notes 1 & 2** to wiki                                                                   | [#268](https://github.com/bounswe/bounswe2025group6/issues/268)<br>[#269](https://github.com/bounswe/bounswe2025group6/issues/269) | [WikiPage/Frontend Meeting Notes](https://github.com/bounswe/bounswe2025group6/wiki) |
| Delivered **Recipe page improvements** (filters, user-dependent discovery, WikiData images)                      | [#275](https://github.com/bounswe/bounswe2025group6/pull/275)<br>[#286](https://github.com/bounswe/bounswe2025group6/pull/286)<br>[#307](https://github.com/bounswe/bounswe2025group6/pull/307)<br>[#308](https://github.com/bounswe/bounswe2025group6/pull/308) <br>| PRs:[#286  ](https://github.com/bounswe/bounswe2025group6/pull/286)<br>[#308](https://github.com/bounswe/bounswe2025group6/pull/308)
| Added **dashboard username fetch & UI polish**                                                                   | [#276](https://github.com/bounswe/bounswe2025group6/pull/276) | [PR #277](https://github.com/bounswe/bounswe2025group6/pull/277) |
| Hid **edit / delete buttons** for non-recipe owners                                                              | [#285](https://github.com/bounswe/bounswe2025group6/pull/285) |[PR #286](https://github.com/bounswe/bounswe2025group6/pull/286) |
| Implemented **Profile Page v2** (show user info, photo upload)                                                   | [#309](https://github.com/bounswe/bounswe2025group6/pull/309)<br>[#310](https://github.com/bounswe/bounswe2025group6/pull/310) |[PR #310](https://github.com/bounswe/bounswe2025group6/pull/310) |
| Added **unit tests** for shared components (Button, ImageUploader, IngredientList)                               | [#315](https://github.com/bounswe/bounswe2025group6/pull/316) | [PR #316](https://github.com/bounswe/bounswe2025group6/pull/316) |
| Authored **Ingredient description endpoint** spec & coordinated backend PR                                       | Issue [#293](https://github.com/bounswe/bounswe2025group6/issues/293)<br>Review PR [#294](https://github.com/bounswe/bounswe2025group6/pull/294) | [PR #294](https://github.com/bounswe/bounswe2025group6/pull/316) |
| Logged **Frontend recipe / general fix PRs** (F 0010, 0012, etc.) | [#276](https://github.com/bounswe/bounswe2025group6/issues/276), [#278](https://github.com/bounswe/bounswe2025group6/issues/278) | [PR #277](https://github.com/bounswe/bounswe2025group6/pull/277) |
| Carried out **“Last General Fixations”** before MS-2 hand-in                                                     | [#332](https://github.com/bounswe/bounswe2025group6/pull/332) | [PR #332]((https://github.com/bounswe/bounswe2025group6/pull/332)) |


### Brief Summary of Contributions


I have started to learn Git and GitHub usage — I was completely new to version-control workflows, so I spent several evenings reading tutorials, trying commands in a dummy repository, and documenting best-practice rules for branching, committing, and PR review. That “sandbox” phase gave me confidence to organise our real project’s wiki: I added a sidebar, personal wiki page, weekly-effort template, and issue / PR guidelines that at first felt like over-engineering but later proved invaluable as the team grew and knowledge had to be shared quickly. The truly difficult stretch came while **defining requirements and the UML class diagram**; our subgroup held marathon sessions, iterating on associations and attributes to be sure no functionality was overlooked, then updated user scenarios and sequence diagrams to stay consistent with the model. Unfortunately, an unexpected wave of political turmoil disrupted the semester, severing our on-campus collaboration for a while, yet when we regrouped for implementation I pivoted to the **frontend team**, eager to learn React, Vite, and modern CSS from scratch. As Ahmet pushed the first layout drafts, I cloned the repo, built components locally, and—after many failed attempts—successfully wired real backend endpoints into the UI. The heaviest time sink was repeatedly resetting the development environment: dropping MySQL tables, re-running Django migrations, seeding data, and starting two servers (backend and Vite dev server) every time schemas changed. Over weeks, I scripted these steps, shaved minutes off each cycle, and focused on incremental “general fixation” PRs that tightened the login/forgot-password flow, recipe and ingredient pages, and community forum interactions, turning initial chaos into a smooth run-and-fix routine that now powers our final demo.

</details>

<details>
<summary>Ali Gökçek (Mobile)</summary>

| Contributions                                                                                                | Related Task(s) (Issue/PR)                                     | Code/Artifact Reference                                                                                                                                                              |
|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Mobile Application Development (Flutter)** |                                                                | `mobile/lib/`                                                                                                                                                                                                   |
| *Authentication & User Management* |                                                                |                                                                                                                                                                                                                   |
| - Implemented Mobile Login Feature (UI & Backend Connection)                                                 | Issue: [#155](https://github.com/bounswe/bounswe2025group6/issues/155) <br> PR: [#157](https://github.com/bounswe/bounswe2025group6/pull/157), [#182](https://github.com/bounswe/bounswe2025group6/pull/182) | `mobile/lib/screens/login_screen.dart`, `mobile/lib/services/auth_service.dart`                                                                                                                                |
| - Created Mobile "Forgot Password" Screen & Connected to Backend                                             | PR: [#159](https://github.com/bounswe/bounswe2025group6/pull/159), [#182](https://github.com/bounswe/bounswe2025group6/pull/182)                                                 | `mobile/lib/screens/forgot_pass_screen.dart`, `mobile/lib/screens/verify_code_screen.dart`, `mobile/lib/screens/new_password_screen.dart`, `mobile/lib/services/auth_service.dart`                         |
| - Implemented Mobile Logout Feature                                                                          | Issue: [#210](https://github.com/bounswe/bounswe2025group6/issues/210) <br> PR: [#217](https://github.com/bounswe/bounswe2025group6/pull/217)                                       | `mobile/lib/screens/dashboard_screen.dart`, `mobile/lib/services/auth_service.dart`, `mobile/lib/services/storage_service.dart`                                                            |
| *Dashboard* |                                                                |                                                                                                                                                                                                                   |
| - Implemented Mobile Dashboard Page                                                                          | Issue: [#207](https://github.com/bounswe/bounswe2025group6/issues/207) <br> PR: [#211](https://github.com/bounswe/bounswe2025group6/pull/211)                                       | `mobile/lib/screens/dashboard_screen.dart`                                                                                                                                                                        |
| *Community Forum* |                                                                |                                                                                                                                                                                                                   |
| - Implemented Core Mobile Community Page/Forum                                                               | Issue: [#218](https://github.com/bounswe/bounswe2025group6/issues/218) <br> PR: [#292](https://github.com/bounswe/bounswe2025group6/pull/292)        | `mobile/lib/screens/community/community_screen.dart`, `mobile/lib/screens/community/post_detail_screen.dart`, `mobile/lib/screens/community/create_post_screen.dart`, `mobile/lib/services/community_service.dart` |
| - Enhanced Community Forum: Auth System Update                                                               | PR: [#255](https://github.com/bounswe/bounswe2025group6/pull/255)                                                       | `mobile/lib/services/auth_service.dart`, `mobile/lib/services/community_service.dart`                                                                                                |
| - Enhanced Community Forum: Implemented Upvote/Downvote Feature                                              | PR: [#256](https://github.com/bounswe/bounswe2025group6/pull/256)                                                       | `mobile/lib/screens/community/post_detail_screen.dart`, `mobile/lib/widgets/comment_card.dart`, `mobile/lib/services/community_service.dart`                                                          |
| - Enhanced Community Forum: Prevented users from editing/deleting others' posts                              | PR: [#265](https://github.com/bounswe/bounswe2025group6/pull/265)                                                       | Backend logic primarily, potentially mobile UI adjustments in `mobile/lib/screens/community/post_detail_screen.dart`                              |
| *General UI/UX & Setup (Mobile)* |                                                                |                                                                                                                                                                                                                   |
| - Researched and Documented Flutter for Mobile Team                                                          | Issue: [#117](https://github.com/bounswe/bounswe2025group6/issues/117)                                                    | Wiki documentation (e.g., [Flutter guides](https://github.com/bounswe/bounswe2025group6/wiki/Flutter-Guide))                                                                                                                    |
| - Initial Flutter Project Setup, Core Navigation, Theming          |               | `mobile/lib/main.dart`, `mobile/pubspec.yaml`, `mobile/lib/theme/app_theme.dart`                                                                                                                                    |
| **Backend Development** |                                                                | `practice-app/backend/fithub/`                                                                                                                                                                                  |
| - Implemented Backend Endpoint with External API Integration                                                 | Issue: [#298](https://github.com/bounswe/bounswe2025group6/issues/298) <br> PR: [#299](https://github.com/bounswe/bounswe2025group6/pull/299)          | `bounswe2025group6/practice-app/backend/fithub/ingredients/views.py`                                                                                              |
| **Project Management, Documentation & Coordination** |                                                                |                                                                                                                                                                                                                   |
| - Coordinated Mobile Subgroup Meeting #1                                                                     | Issue: [#136](https://github.com/bounswe/bounswe2025group6/issues/136)                                                    | [Mobile Meeting Notes 1 (29.04.2025)](https://github.com/bounswe/bounswe2025group6/wiki/Mobile-Subgroup-Meeting-Notes-1)                                                                                         |
| - Revised & Finalized Requirements and Diagrams Based on Feedback                                            | Issue: [#115](https://github.com/bounswe/bounswe2025group6/issues/115)                                                    | Wiki: [UML Sequence Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Sequence-Diagram)                                                                                                                |
| - Updated & Created Sequence Diagrams (Post a question, Rate taste/difficulty, filter recipes)               | Issue: [#107](https://github.com/bounswe/bounswe2025group6/issues/107), [#101](https://github.com/bounswe/bounswe2025group6/issues/101)                                              | Wiki: [UML Sequence Diagram](https://github.com/bounswe/bounswe2025group6/wiki/UML-Sequence-Diagram)                                                                                                              |
| - Created User Scenario 18                                                                                   | Issue: [#93](https://github.com/bounswe/bounswe2025group6/issues/93)                                                     | Wiki: [User Scenario 17](https://github.com/bounswe/bounswe2025group6/wiki/Scenario-17:-A-User-Forgets-Her-Password)                                                                                                          |
| - Documented Meeting Notes 4                                                                                 | Issue: [#80](https://github.com/bounswe/bounswe2025group6/issues/80)                                                     | Wiki: [Meeting Notes 4](https://github.com/bounswe/bounswe2025group6/wiki/Meeting-Notes-4)                                                                                                                          |
| - Created a separate page for elicitation questions & contributed to the first draft                         | Issue: [#69](https://github.com/bounswe/bounswe2025group6/issues/69), [#65](https://github.com/bounswe/bounswe2025group6/issues/65)                                                | Wiki: [Elicitation Questions](https://github.com/bounswe/bounswe2025group6/wiki/Elicitation-Questions)                                                                                                           |
| - Standardized Discussion Template (Changed announcements in discussion tab to discussion template)          | Issue: [#47](https://github.com/bounswe/bounswe2025group6/issues/47)                                                     | GitHub repository's discussions tab                                                                                                                              |
| - Facilitated GitHub Education License Acquisition for Team Members                                          | Issue: [#29](https://github.com/bounswe/bounswe2025group6/issues/29)                                                     | Administrative/Coordination Task                                                                                                                                                                                  |

</details>

<details>
<summary>Seyit Mustafa Demir (Mobile)</summary>

| Contribution                                                             | Related Link                                              | Type of Link  | Artifact Reference                           |
|----------------------------------------------------------------------|-------------------------------------------------------------------|----------------|------------------------------------------|
| Creating Communication Plan                               | [#19](https://github.com/bounswe/bounswe2025group6/issues/19)     | Issue          | Communication Plan Document            |
| Introduction in the Wiki ("Introduce Yourself")           | [#17](https://github.com/bounswe/bounswe2025group6/issues/17)     | Issue          | "Introduce Yourself" Wiki Page       |
| Contribute to GitHub Commands Documentation               | [#27](https://github.com/bounswe/bounswe2025group6/issues/27)     | Issue          | GitHub Commands Documentation        |
| Creating Introduce Yourself Wiki Sidebar & Template       | [#9](https://github.com/bounswe/bounswe2025group6/issues/9)      | Issue          | Wiki Sidebar & Template              |
| Git Usage&Documentation                       | [#27](https://github.com/bounswe/bounswe2025group6/issues/27)     | Issue          | Git Usage Documentation              |
| Delete Weekly Plan                 | [#41](https://github.com/bounswe/bounswe2025group6/issues/41)     | Issue          | Wiki Page Update                    |
| Create the First Draft of User Requirements                       | [#53](https://github.com/bounswe/bounswe2025group6/issues/53)     | Issue          | User Requirements Draft Document     |
| Updating System Requirements                 | [#70](https://github.com/bounswe/bounswe2025group6/issues/70)     | Issue          | System Requirements Document       |
| Create User Scenario 20                       | [#97](https://github.com/bounswe/bounswe2025group6/issues/97)     | Issue          | User Scenario 20 Document          |
| Create UML Class Diagram Draft                 | [#86](https://github.com/bounswe/bounswe2025group6/issues/86)     | Issue          | UML Class Diagram Draft              |
| Review Diagrams                            | [#105](https://github.com/bounswe/bounswe2025group6/issues/105)   | Issue          | Reviewed Diagram Documents         |
| Set a meeting for Mobile Subgroup                            | [#110](https://github.com/bounswe/bounswe2025group6/issues/110)   | Issue          | Meeting Notes/Schedule             |
| Update class diagram(search system class, adding search functions to existing classes) | [#118](https://github.com/bounswe/bounswe2025group6/issues/118)   | Issue          | Updated Class Diagram              |
| Update System Requirements                 | [#120](https://github.com/bounswe/bounswe2025group6/issues/120)   | Issue          | Updated System Requirements Document |
| Initialize Mobile Codebase                            | [#138](https://github.com/bounswe/bounswe2025group6/issues/138) | Issue          | Code                                |
| Initialize Mobile Codebase                            | [PR #139](https://github.com/bounswe/bounswe2025group6/pull/139) | Pull Request | Code                                |
| MOBILE:Implement register feature                       | [#158](https://github.com/bounswe/bounswe2025group6/issues/158) | Issue          | Code                                |
| MOBILE:Implement register feature                       | [PR #172](https://github.com/bounswe/bounswe2025group6/pull/172) | Pull Request | Code                                |
| MOBILE:Implement register feature                       | [PR #166](https://github.com/bounswe/bounswe2025group6/pull/166) | Pull Request | Code                                |
| MOBILE:Implement register feature                       | [PR #202](https://github.com/bounswe/bounswe2025group6/pull/202) | Pull Request | Code                                |
| MOBILE: Review Widget Tests                 | [#169](https://github.com/bounswe/bounswe2025group6/issues/169) | Issue          | Code                                |
| MOBILE:Implement Profile Page                            | [#216](https://github.com/bounswe/bounswe2025group6/issues/216) | Issue          | Code                                |
| MOBILE:Implement Profile Page                            | [PR #219](https://github.com/bounswe/bounswe2025group6/pull/219) | Pull Request | Code                                |
| MOBILE:Implement Recipes feature                       | [#215](https://github.com/bounswe/bounswe2025group6/issues/215) | Issue          | Code                                |
| MOBILE:Implement Recipes feature                       | [PR #247](https://github.com/bounswe/bounswe2025group6/pull/247) | Pull Request | Code                                |
| Add external API integration                      | [PR #297](https://github.com/bounswe/bounswe2025group6/pull/297) | Pull Request | Code                                |
| Profile my recipes - ingredients list fixes               | [PR #278](https://github.com/bounswe/bounswe2025group6/pull/278) | Pull Request | Code                                |
| Creating comment and fix for profile recipe count       | [PR #262](https://github.com/bounswe/bounswe2025group6/pull/262) | Pull Request | Code                                |
| Fix for auth                               | [PR #253](https://github.com/bounswe/bounswe2025group6/pull/253) | Pull Request | Code                                |

</details>


---

## 4. Tools & Processes Evaluation

### ✅ GitHub Scrum Board ([Scrum Board General](https://github.com/orgs/bounswe/projects/85)) ([Scrum Board Personal](https://github.com/orgs/bounswe/projects/85/views/2)) 
- **Strengths**: 
  - Provided real-time visibility into task statuses
  - Drag-and-drop interface made sprint management smooth
  - Clear swimlanes helped visualize ownership and task flow
- **Improvements**:
  - Column definitions (e.g., "In Progress" vs. "In Review") could be refined for clarity
  - WIP (Work-In-Progress) limits should be enforced to prevent task overload
  - The Discussions feature was available but underutilized. Future sprints could benefit from more asynchronous collaboration

### 📝 Issue Templates
- **Lessons Learned**:
  - Standardized templates significantly reduced back-and-forth and formatting errors
  - Helped guide contributors to include expected details such as subtasks, deadlines, and reviewers

### 📚 Wiki
- **Effectiveness**:
  - Extensively used to store centralized documentation, including meeting notes, design documents, and many guidelines.
  - Allowed asynchronous knowledge sharing among team members
  - Needs stronger **interlinking** between related documents for better navigation (e.g., linking meeting notes to corresponding tasks or API specs)

### 💬 Communication & Meetings

- We primarily relied on **GitHub** and **synchronous meetings** (mostly held on Google Meet) to stay aligned.
- **Meetings were highly effective**:
  - Most members consistently attended
  - Updates were communicated promptly and clearly
  - Enabled quick coordination, even without a live chat tool like Slack
- Compared to larger teams (11–12 members), our **9-person team** faced occasional challenges due to limited manpower during busy sprint periods.

### 🧠 Design & Engineering Practices
- We produced **UML Class Diagrams, Use Case Diagrams, and Sequence Diagrams**, which were especially helpful in early design stages
- Initially, the backend team tried a **"design-everything-upfront"** approach:
  - While it helped align on architecture, we faced friction as real needs evolved
  - Eventually shifted to a more agile, iterative design cycle
- Backend code includes:
  - **Automated tests** for model validation and critical endpoints, reducing the need for manual checks
  - A reusable **`TimestampedModel`** abstract class that added `created_at`, `updated_at`, and `deleted_on` fields across nearly all models, which improved traceability and soft-delete handling
  - **JWT authentication**, which worked seamlessly for session and access management
  - **Swagger (OpenAPI)**, which was essential for visualizing and testing endpoints. Especially helpful for frontend-backend sync
  - Deployed application on **DigitalOcean**, enabling cloud access for live testing and demos

### 🧰 Tech Stack
- **Technologies Used**:
  - Docker, Django, React, React Native (Flutter for Mobile)
- **Reflections**:
  - Docker made environment setup and consistency across machines effortless
  - Django allowed rapid prototyping via its ORM system
  - React Native provided shared logic between web and mobile platforms
  - React's component system accelerated frontend UI development
  - Flutter provided a good developer experience for building the mobile app with a single codebase. The wide range of available packages (e.g., http, flutter_secure_storage, flutter_typeahead) accelerated development.
  - We should explore more **CI/CD automation** (e.g., auto-testing, deployment pipelines) in future phases

---

### 📌 Key Takeaways
- Tools like Swagger, Docker, and standardized issue templates improved development speed and clarity
- Effective meetings and clear role ownership made up for the lack of live chat tools like Slack
- Automating backend tests and using reusable patterns (like `TimestampedModel`) saved significant effort
- Being flexible in design and not overcommitting to pre implementation diagrams allowed us to adapt as requirements evolved
- Our toolchain and processes served us well overall, but future improvements in **CI/CD, documentation linkage, and async workflows** could raise team productivity further
- Flutter proved to be a productive choice for mobile development, enabling relatively fast UI development and integration with backend services. Clear API documentation (Swagger) was crucial for mobile-backend sync.
- Flutter's Hot Reload and Hot Restart capabilities were particularly beneficial, significantly speeding up UI iteration and debugging cycles. The integrated Flutter DevTools also proved indispensable for troubleshooting API integrations and optimizing mobile performance
- Testing features like recipe rendering and community interactions with realistic backend data early in development helped identify edge cases (e.g., missing image URLs or oversized API responses). Delaying such tests until late sprints led to rushed fixes.
- One major lesson was the importance of **continuous communication** between backend, frontend, and mobile teams. For example, there was a misunderstanding regarding the **forgot password workflow**: The backend team assumed users would receive an email with a reset link. The mobile team expected a 6-digit verification code. We resolved this by implementing **both workflows**, ensuring compatibility across platforms. We plan to establish **clearer initial agreements** on feature behavior to avoid misalignment.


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
- **Project Plan**: https://github.com/orgs/bounswe/projects/85/views/4  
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

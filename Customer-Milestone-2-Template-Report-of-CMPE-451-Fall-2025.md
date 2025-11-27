# Customer Milestone 2 Report of CMPE 451 Fall 2025


## Summary of Customer Feedback and Reflections

### Customer Feedback from Milestone 1
During the Milestone 1 demo and subsequent discussion with the customer (professor and TAs), several key improvement areas were identified:

- **Domain-specific nutritional information**: The system should display more detailed nutritional information for each recipe, such as carbohydrate, fat, protein, and calorie content, since users may want more comprehensive health data beyond the dietitian-provided health rating alone.
- **Dynamic ingredient translation**: Dynamic ingredients stored in the backend were not yet translated, and the customer emphasized that these should be translated in addition to static content for consistent multilingual support.
- **Multi-country price tracking**: Ingredient prices may vary across countries, and the system should handle multi-country price tracking for recipe cost calculations to serve international users effectively.

### Reflections and Actions Taken in Milestone 2
Based on the Milestone 1 feedback, the team implemented several key improvements:

- **Enhanced Nutritional Data**: We implemented automatic nutritional data generation for all recipes and ingredients. Each recipe now includes the four key metrics (calories, protein, carbs, fat), providing users with richer health insights alongside the dietitian's rating.
- **Extended Localization**: We expanded localization to all dynamic content so that both static and ingredient data appear in the user's preferred language, ensuring consistent multilingual support across the platform.
- **Realistic Price Data**: We enhanced our mock ingredient prices to reflect multiple regions and designed the backend to support future real-world integrations. The MVP includes configurable price datasets and country-based cost calculations.

### New Feedback from Milestone 2 (MVP Demo)
During the MVP milestone presentation on November 25, 2025, the customer provided valuable feedback:

**Positive Reception:**
1. **Generally positive response** to the overall implementation and theatrical presentation style
2. **Appreciated the other profile visit functionality** and user interaction features
3. **Liked the ingredient prices per portion feature** and suggested allowing users to choose the number of portions
4. **Praised the realistic meal planning scenarios** demonstrated during the presentation

**Areas for Improvement:**
5. **Analytics dashboard design** could be enhanced for better user experience
6. **Currency label bug** needs to be fixed - labels aren't changing properly when currency is switched
7. **Dynamic nutritional indicators**: Calorie and protein symbols could change based on being high or low values
8. **Activity Stream implementation** was identified as the most important feature for standards compliance
9. **Direct recipe sharing navigation** should be improved instead of requiring copied shopping list workflow

**Strategic Direction Feedback:**
10. **Focus on healthy recipes for everyone's taste** - emphasis should remain on fitness as priority while ensuring "yummy" factor isn't hindered
11. **Golden information feature**: Add contextual nutritional information under recipes (e.g., "Blueberries contain plenty of antioxidants" for recipes containing blueberries)
12. **Schema.org recipe standard** implementation suggested for better standardization and quality mock recipe discovery
13. **Enhanced filtering tags**: In addition to allergens, add info tags like "Omega 3 rich" and "High Protein" as filters in the meal planner

---

## List and Status of All Project Deliverables

### Completed Deliverables
- [x] **Weekly Reports & Meeting Notes** – [Link to Lab 5, 6, 7 reports and meeting notes in wiki]
- [x] **Milestone Review** – Current document (Customer Milestone 2 Report)
- [x] **Individual Contributions** – Documented below for each team member between Milestone 1 and 2
- [x] **Pre-release Software (v0.2.0-beta)** – [Link to customer-milestone-2_cmpe451-fall2025 release]
- [x] **Dockerized Applications** – Containerized web and mobile applications with proper environment configuration
- [x] **README Documentation** – Updated build and deployment instructions for both development and production

### Technical Implementation Status (MVP Features)

#### Core Meal Planning System
- [x] **Meal Planner Implementation** – **Completed**: Full meal planning functionality with recipe selection, random generation, filtering, and plan management
- [x] **Recipe Search & Filtering** – **Completed**: Comprehensive filtering by cost, nutrition, time, ratings, dietary preferences, and allergens
- [x] **Saved Meal Plans** – **Completed**: Plan saving, loading, editing, deletion, and duplication functionality
- [x] **Shopping List Generation** – **Completed**: Multi-market price comparison, ingredient consolidation, and cost optimization

#### User Interaction Features (MVP Core)
- [x] **Bookmark Functionality** – **Completed**: Recipe bookmarking and unbookmarking across all platforms
- [x] **Following System** – **Completed**: User following, follower management, and profile navigation
- [x] **User Analytics** – **Completed**: Activity tracking, user insights, and engagement metrics
- [x] **Recipe Rating System** – **Completed**: Difficulty and taste rating submission and display

#### Enhanced Localization & Accessibility
- [x] **Dynamic Content Translation** – **Completed**: Ingredient-level translation and comprehensive multi-language support
- [x] **Nutritional Information Enhancement** – **Completed**: Complete calorie, protein, carbs, and fat data for all recipes
- [x] **Multi-Currency Price Support** – **Completed**: TL/USD conversion with user preference persistence
- [x] **WCAG 2.1 AA Compliance** – **Completed**: Color contrast, keyboard navigation, and screen reader support

#### Testing Infrastructure
- [x] **Comprehensive Unit Testing** – **Completed**: 97.3% frontend passing rate, ~80% backend coverage, ~90% mobile coverage
- [x] **End-to-End Testing** – **Completed**: Selenium WebDriver implementation for critical user workflows
- [x] **Integration Testing** – **Completed**: Cross-platform API validation and data flow verification

#### Admin and Moderation Features (Continued from Milestone 1)
- [x] **Report Management System** – **Maintained**: Continued functionality from Milestone 1 with enhancements
- [x] **Admin Dashboard** – **Enhanced**: Improved analytics and user management capabilities
- [x] **Content Moderation** – **Maintained**: Continued safe community environment management

### Documentation and Process Deliverables
- [x] **Unit Test Coverage Documentation** – Comprehensive testing strategy and results documentation
- [x] **Demo Scenarios and Data Strategy** – Realistic demo preparation with populated database
- [x] **Requirements Compliance Review** – Status of all software requirements with gap analysis
- [x] **Customer Feedback Integration** – Documented responses to Milestone 1 and 2 feedback

### Deployment Infrastructure
- [x] **Production Environment** – Live deployment with HTTPS configuration and domain setup
- [x] **Docker Configuration** – Complete containerization with environment variable management
- [x] **CI/CD Pipeline** – Automated deployment process for continuous integration
- [x] **Mobile Build Process** – Dockerized mobile application building and deployment

---

## Evaluation of Deliverables Status and Impact on Project Plan (Reflection)

### Milestone 2 Achievement Summary
*Provide an honest assessment of what was accomplished, challenges faced, and lessons learned.*

#### Successes
- [List major achievements and successful implementations]
- [Highlight areas where the team exceeded expectations]
- [Note improvements in development process since Milestone 1]

#### Challenges and Solutions
- [Document technical challenges encountered]
- [Explain how team coordination issues were addressed]
- [Describe any scope adjustments made during development]

#### Impact on Future Milestones
- [How Milestone 2 results affect Milestone 3 planning]
- [Adjustments needed for the final project timeline]
- [Lessons learned that will improve future development]

---

## Evaluation of Tools and Processes Used to Manage Team Project

### Continued Tool Usage
*Document which tools and processes from Milestone 1 were continued and how they performed:*

- **Communication:** [Google Meet, WhatsApp, etc. - effectiveness assessment]
- **Development:** [GitHub, Docker, etc. - any improvements made]
- **Documentation:** [Wiki, Google Docs, etc. - how well they served the team]

### New Tools and Processes
*Document any new tools or processes adopted for Milestone 2:*

- **[Tool/Process Name]:** [Description, rationale for adoption, effectiveness]
- **[Testing Tools]:** [If new testing frameworks were adopted]
- **[Development Tools]:** [Any new development or deployment tools]

### Process Improvements
- [Changes made to development workflow based on Milestone 1 experience]
- [Improvements to team communication and coordination]
- [Enhanced documentation or review processes]

### Areas for Further Improvement
- [Identified weaknesses in current processes]
- [Plans for process improvements in final milestone]

---

## Requirements Addressed in This Milestone

*Provide detailed progress on requirements implementation with current status:*

### Meal Planning & Nutrition Features
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**

### Recipe Management Enhancements  
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**

### Community Features
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**

### Multi-market Integration
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**

### Performance & Security
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**
- **[Requirement ID]:** [Description] - Status: **[Completed/In Progress/Not Started]**

### Requirements Progress Legend
- **Completed**: Feature is implemented, tested, documented, and deployed
- **In Progress**: Development started but not yet complete
- **Not Started**: Planned for future milestone

---

## Planning and Team Process

### Changes Since Milestone 1
*Document specific changes made to improve development process:*

#### Process Improvements Implemented
Based on Milestone 1 reflection, the team implemented several key process improvements:

- **Early Task Completion**: Tasks are now completed at least one week before deadlines to avoid last-minute issues, addressing the main challenge from Milestone 1
- **Weekly Automated Deployment**: Implemented automated production deployment process to speed up delivery and testing, eliminating delays from manual deployment
- **Enhanced Cross-team Communication**: Increased communication between teams to resolve blockers quickly through more frequent WhatsApp updates and Google Meet coordination sessions
- **Improved Integration Testing**: Enhanced cross-team testing before merging to reduce integration conflicts, with each subgroup performing integration validation

#### Impact Assessment
These changes significantly improved team productivity and delivery quality:
- **Reduced Integration Conflicts**: Earlier completion and better cross-team testing minimized last-minute merge issues
- **Improved Code Quality**: More time for review and refinement led to higher quality implementations
- **Better Customer Preparation**: Early completion allowed proper demo preparation and realistic data population
- **Enhanced Team Coordination**: Regular subgroup meetings (Frontend, Backend, Mobile) combined with weekly general meetings improved workflow

### Plan for Completing the Project

#### Remaining Work for Final Milestone (Milestone 3)
Based on our roadmap and customer feedback, the following features remain for final implementation:
- **Activity Stream for Standards Compliance**: Identified by customer as most important feature
- **Q&A Forum Implementation**: Expert/Dietitian answer permissions and question platform
- **Recipe Approval System**: Dietitian approval workflow and user progression system
- **Golden Information Feature**: Contextual nutritional information under recipes
- **Enhanced Filtering Tags**: "Omega 3 rich" and "High Protein" filters in meal planner
- **Schema.org Recipe Standard**: Implementation for better standardization

#### Risk Assessment and Mitigation
- **Technical Risk**: Activity Stream complexity → Early prototype development and standards research
- **Time Risk**: Multiple new features → Prioritize by customer importance (Activity Stream first)
- **Integration Risk**: New features with existing system → Incremental development and testing
- **Standards Compliance Risk**: W3C Activity Streams implementation → Dedicated standards review session

### GitHub Projects Board Documentation

The team utilizes GitHub Projects with comprehensive milestone tracking and issue management:

**MVP Milestone Views:**
- [[MVP Milestone View 1](https://github.com/orgs/bounswe/projects/134/views/5?filterQuery=milestone%3A%22CMPE451+MVP+Milestone%22)](https://github.com/orgs/bounswe/projects/134/views/5?filterQuery=milestone%3A%22CMPE451+MVP+Milestone%22)
- [[MVP Milestone View 2](https://github.com/orgs/bounswe/projects/134/views/4?filterQuery=milestone%3A%22CMPE451+MVP+Milestone%22)](https://github.com/orgs/bounswe/projects/134/views/4?filterQuery=milestone%3A%22CMPE451+MVP+Milestone%22)

**Tracking Methodology:**
- GitHub Projects using **labels**, **milestones**, and **views** to visualize progress and dependencies
- Each issue assigned to team member and linked to relevant milestone
- Weekly progress reviews during lab sessions and general meetings
- Issue labeling system (frontend, backend, mobile) for task grouping and coordination

### Updated Project Timeline

**Development Practices Maintained:**
- **Iterative Development**: Issue-based development using feature branches
- **Quality Assurance**: Peer reviews on pull requests to ensure code quality and consistent standards  
- **Integration Testing**: Regular integration and testing after each major feature implementation
- **Documentation**: Comprehensive wiki maintenance and meeting note documentation

**Weekly Meeting Structure:**
- **General Team Meetings**: Weekly coordination across all subgroups for task assignment and evaluation
- **Subgroup Meetings**: Frontend, Backend, and Mobile teams hold weekly focused development sessions
- **Lab Sessions**: Weekly progress reviews and milestone coordination with instructors

**Coordination Tools:**
- **GitHub**: Primary tool for issue tracking, code review, and project management
- **WhatsApp**: Daily communication and quick problem-solving
- **Google Meet**: Weekly subgroup sync meetings and general team coordination
- **Wiki Documentation**: Shared knowledge base for decisions, meeting notes, and technical specifications

---

## Utilized Standards

*Document the key W3C standards applied in your project. For each standard, you must:*

### Web Content Accessibility Guidelines (WCAG 2.1)
- **Standard:** [WCAG 2.1 AA Level]
- **Implementation:** [Link to relevant GitHub issue/PR]
- **Description:** [How implementation fulfills the requirements - e.g., color contrast ratios, keyboard navigation, screen reader support]

### Internationalization (i18n)
- **Standard:** [W3C Internationalization Guidelines]
- **Implementation:** [Link to relevant GitHub issue/PR] 
- **Description:** [How language switching, RTL support, and locale formatting fulfill internationalization requirements]

### HTML5 Semantic Markup
- **Standard:** [HTML5 Specification]
- **Implementation:** [Link to relevant GitHub issue/PR]
- **Description:** [How semantic elements and accessibility attributes fulfill web standards]

### Progressive Web App Standards
- **Standard:** [PWA Specifications]
- **Implementation:** [Link to relevant GitHub issue/PR]
- **Description:** [If applicable - service workers, manifest, responsive design]

### API Design Standards
- **Standard:** [RESTful API Design Principles]
- **Implementation:** [Link to relevant GitHub issue/PR]
- **Description:** [How backend API design follows REST principles and HTTP standards]

---

## UX Design

*Demonstrate how your project's design actively embodies principles of accessibility and inclusivity for smart environments.*

### 1. Key Use Case Description

**Use Case:** Smart Budget-Conscious Cross-Cultural Meal Planning

**Scenario:** Based on our Milestone 2 demo scenarios, we demonstrate a realistic cross-generational, cross-cultural use case that showcases our system's smart environment capabilities.

**Primary Scenario - Kevin (20, Erasmus Student in Turkey):**
Kevin is an international student in Turkey who needs to plan affordable, nutritious meals while managing his budget constraints and dietary preferences. He uses the mobile app to:
1. Convert prices from Turkish Lira to USD for familiar budget planning
2. Switch to American date format (MM/DD/YYYY) for cultural familiarity
3. Discover recipes through community interaction and social features
4. Plan meals considering both nutrition and cost factors
5. Generate and share shopping lists with family support network

**Secondary Scenario - Zeynep (48, Mother in Turkey):**
Zeynep receives Kevin's shopping list and uses it as an opportunity for English language practice while helping her son eat healthier:
1. Reviews ingredients using English-Turkish translation features
2. Analyzes nutritional content to find healthier alternatives
3. Explores recipe creators' profiles for better options
4. Makes informed decisions based on nutritional data (protein, fat content)
5. Provides feedback through rating and following systems

### 2. Analysis: Connecting Use Case to Principles

#### Accessibility
*How does your system ensure the use case is usable by people with a wide range of abilities?*

**Visual Accessibility:** 
- **WCAG 2.1 AA Compliance**: Implemented minimum color contrast ratios (4.5:1 for normal text, 3:1 for large text) across all platforms
- **Responsive Design**: Multi-device support from mobile to desktop with consistent functionality
- **Clear Navigation**: Intuitive interface design with easily identifiable buttons and clear visual hierarchy

**Motor Accessibility:**
- **Touch-Friendly Design**: Mobile interface optimized for touch interactions with appropriate target sizes
- **Keyboard Navigation**: Full keyboard accessibility on web platform for users with motor impairments
- **Multi-Platform Access**: Users can switch between mobile and web based on their accessibility needs

**Cognitive Accessibility:**
- **Consistent Layouts**: Similar interface patterns across different sections reduce cognitive load
- **Clear Language Options**: Multi-language support (English/Turkish) with consistent translations
- **Progressive Disclosure**: Complex features like meal planning broken into manageable steps
- **Error Prevention**: Form validation and clear feedback messages help prevent user errors

**Specific Implementation Examples:**
- Color contrast testing and adjustment for all UI elements during development
- Translation feature implementation allowing users to switch languages contextually (ingredient-level translation)
- Simplified navigation flows that accommodate different technical skill levels

#### Inclusivity  
*How does your system consider and accommodate diverse user needs, backgrounds, or contexts?*

**Economic Diversity:**
- **Budget-Conscious Features**: Multi-market price comparison (A101, ŞOK, Migros, BIM) enabling users to find most affordable options
- **Portion-Based Pricing**: Cost calculation per serving helps users understand real meal costs
- **Shopping List Optimization**: Consolidates ingredients across meals to minimize shopping complexity and cost

**Cultural Diversity:**
- **Multi-Language Support**: Complete English-Turkish localization including dynamic content translation
- **Cultural Date Formats**: Support for different date format preferences (DD/MM/YYYY vs MM/DD/YYYY)
- **Currency Flexibility**: Multi-currency support (TL, USD) for international users
- **Diverse Recipe Content**: Recipes from various cultural backgrounds accommodate different taste preferences

**Technology Access Diversity:**
- **Cross-Platform Design**: Full functionality available on both mobile and web platforms
- **Offline Capabilities**: Mobile app features work offline for users with limited internet access
- **Low-Bandwidth Optimization**: Efficient data usage for users with limited data plans

**Specific Implementation Examples:**
- Demo scenarios specifically showcase international student use case representing common university diversity
- Family support network integration (Kevin-Zeynep scenario) accommodates different levels of technical literacy
- Multi-generational usage patterns with appropriate language and cultural adaptations

#### Ethical Considerations
*What potential ethical risks did you identify and what design features mitigate them?*

**Identified Risks and Mitigations:**

**Privacy Risk: User Dietary and Health Data Exposure**
- **Risk**: Personal dietary preferences, health conditions, and eating patterns could be misused
- **Mitigation**: Minimal data collection principle - only essential information required; user-controlled privacy settings; secure data transmission and storage

**Bias Risk: Algorithmic Bias in Recipe Recommendations**
- **Risk**: Recipe recommendation system could favor certain cultural cuisines or dietary approaches
- **Mitigation**: Diverse recipe database with multiple cultural representations; transparent filtering system allowing user control; community-driven content preventing single-source bias

**Economic Exploitation Risk: Price Manipulation or Unfair Market Advantages**
- **Risk**: Price comparison feature could be manipulated or favor certain retailers
- **Mitigation**: Multi-market approach ensuring competition; transparent price sourcing; user choice in retailer selection rather than forced recommendations

**Cultural Sensitivity Risk: Dietary and Religious Restrictions**
- **Risk**: Inadequate consideration of religious or cultural dietary restrictions
- **Mitigation**: Comprehensive allergen and dietary preference system; user-controlled filtering; respectful representation of different dietary approaches

**Digital Divide Risk: Excluding Users with Limited Technology Access**
- **Risk**: Advanced features might exclude users with older devices or limited technical skills
- **Mitigation**: Progressive enhancement approach; essential features work on basic devices; clear, intuitive interface design; multi-platform accessibility

---

## Testing

*Demonstrate a thoughtful, multi-layered approach to ensuring product quality and reliability.*

### Testing Strategy Overview
Our testing approach encompasses multiple layers to ensure comprehensive coverage and reliability of the FitHub platform. The team successfully implemented comprehensive testing across all three platforms during Milestone 2.

### Unit Tests

#### Frontend Unit Tests
**Coverage:** 97.3% passing (476/488 tests across 24 test suites)

**Test Statistics:**
- **Total Test Suites**: 24
- **Passed Test Suites**: 22  
- **Failed Test Suites**: 2
- **Total Tests**: 488
- **Passed Tests**: 476
- **Failed Tests**: 3
- **Skipped Tests**: 9

**Key Test Categories:**
- **Authentication & Authorization** (8-14 tests per component): Login/logout, registration, email verification, password reset flow, admin access control
- **Recipe Management** (16 tests): Recipe upload workflow, validation, ingredient management, image upload
- **Meal Planning** (20 tests): Recipe selection, random plan generation, filter management (2 pagination tests failing due to UI format changes)
- **Community Features** (20-26 tests): Post creation, voting, comments, profile management (1 tag translation test failing)
- **Shopping & Ingredients** (18-11 tests): Shopping list generation, ingredient management, cost calculations
- **UI Components** (7-12 tests): Button components, image uploader, form validation

**Rationale:** Frontend tests focus on critical user interactions, authentication flows, and core business logic. The high passing rate demonstrates robust component functionality and user experience validation.

#### Backend Unit Tests  
**Coverage:** ~100% coverage (Django test framework)

**Test Statistics:**
- **Total Test Files**: 15+
- **Total Test Cases**: 400+ 
- **Total Integration Tests**: 50+ (across 3 dedicated integration test files)

**Comprehensive Test Coverage by App:**

**API App (150+ test cases):**
- **Models (40+ tests)**: PasswordResetCode, PasswordResetToken, LoginAttempt, HealthRating, Dietitian, RecipeRating, RegisteredUser
- **Serializers (30+ tests)**: UserRegistration, Login, Password Reset, HealthRating, RegisteredUser validation
- **Views (50+ tests)**: Authentication endpoints, user profile management, health rating permissions, email verification
- **Additional (30+ tests)**: API endpoint integration, rating workflows, unbookmark functionality

**Recipes App (100+ test cases):**
- **Recipe Model (30+ tests)**: Creation, validation, cost calculation, nutrition calculation, allergen aggregation, soft deletion
- **Recipe ViewSet (20+ tests)**: CRUD operations, meal planner filtering, pagination, authentication
- **Recipe Serializers (15+ tests)**: List, detail, create, and update serialization with proper field inclusion
- **Recipe Ingredients (15+ tests)**: Ingredient relationships, unit conversions, cost/nutrition calculations
- **Supporting Models**: Recipe allergens, dietary info, likes, recipe count with badge system

**Ingredients App (40+ test cases):**
- **Ingredient Model (25+ tests)**: Unit conversions (kg↔g, l↔ml), nutrition calculations, multi-market pricing, currency conversion (USD↔TRY)
- **Ingredient Serializers (10+ tests)**: Field serialization, nutrition info, price calculations, Wikidata integration
- **Ingredient ViewSet (10+ tests)**: Listing, retrieval, name-based lookup with whitespace normalization
- **Wikidata Integration (6+ tests)**: External API connection, data storage, relationship management

**Forum App (10+ test cases):**
- **Forum Post Models**: Creation with tags, default values, string representation
- **Comment System**: Comment creation, upvoting/downvoting, nested replies, non-commentable post validation

**Reports App (40+ test cases):**
- **Report Models**: Report creation, type validation, status transitions, chronological ordering
- **Report Serializers**: Content type validation (recipe/post/comment), reporter information inclusion
- **Admin Resolution**: Admin-only resolution actions, content deletion/preservation, permission enforcement

**Integration Tests (50+ test cases across 3 files):**
- **Core Integration Tests**: Complete user workflows from registration through content creation and interaction
- **Edge Case Integration**: Authentication failures, invalid data handling, permission enforcement
- **Complex Workflow Integration**: Multi-user scenarios, concurrent operations, performance testing

**Key Business Logic Validation:**
- **Security**: Authentication, authorization, rate limiting, token management, password hashing
- **Data Integrity**: Model constraints, foreign key relationships, unique constraints, validation rules
- **Business Rules**: Recipe cost calculations, nutrition aggregation, unit conversions, currency conversions
- **User Experience**: Clear error messages, graceful edge case handling, idempotent operations

**Critical Test Scenarios:**
- **Authentication Workflows**: Registration → email verification → login → password reset (both code and link methods)
- **Recipe Management**: Create → update ingredients → calculate costs/nutrition → aggregate allergens → soft delete
- **User Interactions**: Follow/unfollow workflows, recipe bookmarking, rating submissions with stat updates
- **Admin Operations**: Report creation → admin review → content resolution (keep/delete)
- **Data Calculations**: Multi-market pricing with currency conversion, nutrition info with unit conversion

**Rationale:** Backend tests ensure API reliability, data integrity, and business rule enforcement. The comprehensive coverage validates that all endpoints work correctly, data relationships are maintained, security measures are enforced, and complex calculations (costs, nutrition, unit conversions) are accurate across different markets and currencies.


#### Mobile Unit Tests
**Coverage:** ~90% coverage (Flutter test framework - 10 test files)

**Key Test Categories:**
- **Authentication Flows**: Login, registration, password reset, email verification
- **User Interactions**: Recipe browsing, meal planning, community features  
- **Data Persistence**: Local storage, user preferences, offline capabilities
- **UI Components**: Screen rendering, navigation, form validation

**Recent Improvements:**
- Fixed 8 test files that broke during CMPE451 changes
- Added 4 scenario-specific tests for user workflows
- Increased test coverage and reliability across all major features

**Rationale:** Mobile tests validate cross-platform compatibility and ensure consistent functionality between web and mobile experiences.

### Integration Tests

#### Backend Integration Tests
**Coverage:** 50+ integration test cases across 3 comprehensive test files

**Test Categories:**

**Core Integration Tests (`api/tests/test_integration.py`):**
- **Complete Authentication Workflows** (3 tests): Registration → email verification → login, password reset via 6-digit code, password reset via email link
- **Recipe Lifecycle Management** (3 tests): Complete CRUD operations with ingredients, search and filtering across all attributes, ingredient-recipe relationship validation
- **User Social Interactions** (3 tests): Follow/unfollow workflows with bidirectional relationships, recipe bookmarking with user isolation, recipe liking with toggle functionality
- **Forum Operations** (1 test): Post creation → commenting → voting → discussion thread management
- **Report Resolution Workflow** (1 test): Report creation → admin review → content resolution (keep/delete)
- **Rating Systems** (2 tests): Recipe rating (taste/difficulty) with stat updates, health rating by dietitians with permission enforcement
- **Cross-Module Integration** (2 tests): User profile aggregation with recipe counts and badges, complete user journey validation

**Edge Case Integration Tests (`api/tests/test_integration_edge_cases.py`):**
- **Authentication Edge Cases** (7 tests): Duplicate registration prevention, inactive user handling, password reset code expiration, invalid token rejection
- **Recipe Edge Cases** (9 tests): Invalid meal type rejection, negative time validation, non-existent ingredient handling, permission enforcement for updates/deletions
- **User Interaction Edge Cases** (5 tests): Self-follow prevention, invalid user/recipe handling, duplicate action prevention
- **Forum Edge Cases** (5 tests): Invalid tag validation, empty title rejection, non-existent post handling, invalid vote type rejection
- **Report Edge Cases** (4 tests): Invalid content validation, report type validation, admin permission enforcement
- **Rating Edge Cases** (5 tests): Invalid rating values, permission checks for health ratings, non-existent recipe handling

**Complex Workflow Integration Tests (`api/tests/test_integration_complex.py`):**
- **Multi-User Recipe Sharing**: Recipe creation → discovery → bookmarking → rating by multiple users
- **Forum Discussion Workflows**: Post creation → multi-user commenting → voting → thread maintenance
- **Performance Testing**: Recipe creation with 20+ ingredients, concurrent like operations, bulk recipe operations (50+ recipes)
- **Network Relationship Testing**: Complex follow networks with bidirectional relationships
- **Content Modification Impact**: Recipe updates preserving existing bookmarks and relationships
- **Bulk Operations**: Mass content creation → filtering → search performance validation

**Integration Test Validation Approach:**
- **End-to-End Workflow Testing**: Complete user journeys from registration through content interaction
- **Multi-Component Validation**: Tests verify models, serializers, views, and external services work together
- **Real User Flow Simulation**: Tests mirror actual user behavior patterns
- **Data Flow Verification**: Ensures data moves correctly through the entire system
- **Performance Under Load**: Concurrent operations and bulk data handling
- **Business Rule Enforcement**: Complex business logic validation across modules

**Rationale:** Integration tests ensure that while individual components work correctly (validated by unit tests), the complete system functions seamlessly when all components work together. They validate realistic user scenarios, data consistency across modules, performance under realistic conditions, and proper error handling in complex workflows.

#### API Integration Tests
**Description:** End-to-end testing of frontend-backend communication

**Key Scenarios:**
- **Recipe Discovery Workflow**: Search → filter → detailed view → meal plan addition
- **Meal Planning Pipeline**: Recipe selection → plan creation → shopping list generation
- **User Authentication**: Registration → verification → login → profile management
- **Community Interactions**: Post creation → voting → commenting → reporting

**Rationale:** Integration tests ensure seamless data flow between platforms and validate complete user workflows.

### End-to-End (E2E) Tests

#### Selenium WebDriver Implementation
**Tool:** Selenium WebDriver (newly implemented in Milestone 2)

**Critical User Workflows:**
1. **Authentication Flow**: Registration → email verification → login → dashboard access
2. **Meal Planning Journey**: Recipe discovery → meal plan creation → shopping list generation → sharing
3. **Community Engagement**: Profile browsing → following users → recipe bookmarking → community posting

**Cross-Platform Testing:**
- **Web Application**: Chrome, Firefox, Safari, Edge compatibility
- **Responsive Design**: Desktop, tablet, mobile breakpoints
- **Mobile Application**: iOS and Android device testing

**Rationale:** E2E tests validate complete user journeys and ensure consistent functionality across different browsers and devices.

### Testing Results Summary

#### Overall Test Health
- **Frontend**: 97.3% passing rate (476/488 tests)
- **Backend**: ~100% coverage with comprehensive endpoint testing
- **Mobile**: ~90% coverage with scenario-specific validation
- **Integration**: All critical workflows validated
- **E2E**: Cross-browser compatibility confirmed

#### Known Issues and Resolutions
1. **Frontend Pagination Tests (2 failures)**: Display format changed from "Page X of Y" to "X / Y" - tests need updating
2. **Frontend Tag Translation (1 failure)**: i18n mock needs proper translation keys for post tags
3. **All other platforms**: No critical test failures affecting core functionality

#### Quality Assurance Process
- **Pre-merge Testing**: All PRs require passing tests before merge approval
- **Continuous Integration**: Automated test execution on each commit
- **Manual Testing**: Exploratory testing for user experience validation
- **Cross-team Review**: Mobile, frontend, and backend teams review each other's test strategies

### Test Coverage by Functionality

#### Meal Planning System (Core MVP Feature)
- ✅ Recipe search and filtering (Frontend + Backend + Mobile)
- ✅ Meal plan creation and management (All platforms)
- ✅ Shopping list generation (All platforms)  
- ✅ Cost calculation across multiple markets (Backend + Frontend)

#### User Interaction Features
- ✅ User following and bookmarking (All platforms)
- ✅ Profile management and navigation (All platforms)
- ✅ Community posting and voting (All platforms)
- ✅ Recipe rating and feedback (All platforms)

#### System Reliability
- ✅ Authentication and authorization (All platforms)
- ✅ Data persistence and retrieval (Backend + Mobile)
- ✅ Error handling and validation (All platforms)
- ✅ Performance under load (Backend testing)

---

## Individual Contributions

*This section should only include personal contributions between Customer Milestone 1 and Customer Milestone 2.*

*Each team member should add their individual contribution using the format below, sorted alphabetically by surname:*

---

### [Team Member Name]

**Responsibilities:** [General description of responsibilities assigned to you]

**Main Contributions:** [Overall description of contributions to the project until Customer Milestone 2]

**Significant Issues:** *(Only share most significant top 3 issues per category)*

#### Code-related Issues:
1. **[Issue Title]** [[[Issue #XXX](https://claude.ai/chat/link)](link)] - [Brief description of your contribution]
2. **[Issue Title]** [[[Issue #XXX](https://claude.ai/chat/link)](link)] - [Brief description of your contribution]  
3. **[Issue Title]** [[[Issue #XXX](https://claude.ai/chat/link)](link)] - [Brief description of your contribution]

#### Non-code-related Issues:
1. **[Issue Title]** [[[Issue #XXX](https://claude.ai/chat/link)](link)] - [Brief explanation]
2. **[Issue Title]** [[[Issue #XXX](https://claude.ai/chat/link)](link)] - [Brief explanation]
3. **[Issue Title]** [[[Issue #XXX](https://claude.ai/chat/link)](link)] - [Brief explanation]

**Pull Requests:**
- **Created:** [[[PR #XXX](https://claude.ai/chat/link)](link)] - [Description]
- **Created:** [[[PR #XXX](https://claude.ai/chat/link)](link)] - [Description]
- **Reviewed:** [[[PR #XXX](https://claude.ai/chat/link)](link)] - [Description of review contribution]
- **Merged:** [[[PR #XXX](https://claude.ai/chat/link)](link)] - [Description]

**Conflicts and Resolutions:**
*If you experienced any conflicts regarding pull requests:*
- [Brief summary of conflicts and how they were resolved]

**Additional Information:** [Any additional significant tasks not listed above]

### Bahadır Demirel
**Responsibilities:** I was responsible for the frontend translation of the web application to ensure it supports multiple languages. Additionally, I was assigned the task of creating an analytics display to show important data about the system's usage to the administrators.

**Main Contributions:** For Customer Milestone 2, I successfully implemented the i18n library to handle all translations. Since the project is dynamic, I constantly updated the translation files whenever new pages were created or content was changed. This required me to commit a high number of Pull Requests (PRs) to the GitHub repository to keep the translations synchronized. I also completed the analytics dashboard, which now fetches and displays the total number of users, comments, and recipes.

**Significant Issues:**
#### Code-related Issues:
1. **[FRONTEND - Implement Translation Sections]** [[Issue #624](https://github.com/bounswe/bounswe2025group6/issues/624)] - [Translating sections are added]
2. **[FRONTEND - Implement Analytics Feature]** [[Issue #571](https://github.com/bounswe/bounswe2025group6/issues/571)] - [Analytics data is fetched and displayed on dashboard]
3. **[FRONTEND - Implement Unit Tests and Missing Translation Sections]** [[Issue #632](https://github.com/bounswe/bounswe2025group6/issues/632)] - [Implemented unit tests and translated missing parts]

#### Non-code-related Issues:
1. **[Add Demo Data]** [[Issue #609](https://github.com/bounswe/bounswe2025group6/issues/609)] - [Entered mock data for MVP Demo Day]
2. **[Add Week 8 Weekly Efforts]** [[Issue #570](https://github.com/bounswe/bounswe2025group6/issues/570)] - [Tracked team members' contributions for weekly report.]

**Pull Requests:**
- **Created:** [[PR #523](https://github.com/bounswe/bounswe2025group6/pull/523)] - [Compe352 texts converted to Cmpe451 in web pages]
- **Created:** [[PR #552](https://github.com/bounswe/bounswe2025group6/pull/552)] - [Unit tests for EmailVerification/LoginVerification/RegisterVerification]
- **Created:** [[PR #572](https://github.com/bounswe/bounswe2025group6/pull/572] - [Implemented analytics to dashboard]
- **Created:** [[PR #625](https://github.com/bounswe/bounswe2025group6/pull/625] - [Implemented translation for changed/created pages]
- **Created:** [[PR #633](https://github.com/bounswe/bounswe2025group6/pull/633] - [Implemented translation for missed parts and implemented unit tests]
- **Reviewed:** [[PR #564](https://github.com/bounswe/bounswe2025group6/pull/564)] - [Selenium setup and implemented e2e test files]

**Conflicts and Resolutions:** Translating was really hard because it takes too many times to translate and I had to translate every time when a new page is created or an existant page is changed. That's why it took so many times. Also, I tried to implement unit tests in PR#633, but I couldn't be able to do it. Thanks to Ahmet Selçuk, he helped me to fix it. He is the star of the team in this semester.

---

### Seyit Mustafa Demir


**Responsibilities:** I was responsible for implementing core interactive features within the mobile application, specifically focusing on recipe details, user engagement, and search functionality. My primary duties included developing the recipe rating system, displaying nutritional and cost information with currency conversion, and ensuring the "Discover Recipes" page offered a seamless user experience through advanced filtering and pagination. I also took charge of generating mock data for milestones.

**Main Contributions:** For this milestone, I focused heavily on enriching the recipe detail view. I successfully implemented the display of nutritional values and ingredient costs, including complex currency conversion logic to suit user preferences. I built the backend-integrated rating system allowing users to CRUD (Create, Read, Update, Delete) ratings. A significant portion of my effort went into the "Discover Recipes" page, where I fixed the pagination flow and revamped the filtering UI/UX to align with backend logic. Additionally, I contributed to quality assurance by writing unit tests for recipe cards and profile sections, and I generated real-life mock data to ensure our MVP Demo Day presentation was realistic.

**Significant Issues:**

**Code-related Issues:**
* [MOBILE - Improve Discover Recipes Page] [[Issue #610](https://github.com/bounswe/bounswe2025group6/issues/610)] - [Fixed pagination flow and aligned filters with backend logic]
* [MOBILE - Implement Recipe Rating Functionality] [[Issue #514](https://github.com/bounswe/bounswe2025group6/issues/514)] - [Implemented the rating system allowing users to rate recipes]
* [MOBILE - Implement Cost & Currency Features] [[Issue #525](https://github.com/bounswe/bounswe2025group6/issues/525)] - [Implemented cost calculation and currency display logic]

**Non-code-related Issues:**
* [Generate Example Data] [[Issue #586](https://github.com/bounswe/bounswe2025group6/issues/586)] - [Generated real-life mock data for Milestone 2 demo]
* [Add Meeting Notes 4] [[Issue #505](https://github.com/bounswe/bounswe2025group6/issues/505)] - [Documented meeting notes and lab outcomes]

**Pull Requests:**

**Created:**
* [[PR #619](https://github.com/bounswe/bounswe2025group6/pull/619)] - [Improved Discover Recipes page: pagination fixes, filter UI/UX enhancements and tests]
* [[PR #530](https://github.com/bounswe/bounswe2025group6/pull/530)] - [Implement rating system with CRUD operations for recipes]
* [[PR #540](https://github.com/bounswe/bounswe2025group6/pull/540)] - [Enhance recipe details with nutrition and cost information]

**Reviewed:**
* [[PR #618](https://github.com/bounswe/bounswe2025group6/pull/618)] - [Fix Ingredient Search Bug and Add Missing Ingredient]
* [[PR #539](https://github.com/bounswe/bounswe2025group6/pull/539)] - [MOBILE - Meal planner implementation review]
* [[PR #537](https://github.com/bounswe/bounswe2025group6/pull/537)] - [MOBILE - Implement Follow/Unfollow Functionality review]

**Conflicts and Resolutions:**
Aligning the "Discover Recipes" page filtering logic with the backend API was the most challenging part of this milestone. The pagination flow initially conflicted with how the filters were applied, causing data inconsistencies. To resolve this, I had to refactor the frontend logic and communicate frequently with the backend team to ensure our query parameters matched their expectations perfectly.

---


### Celil Özkan
#### **Responsibilities**
I continued working as a core member of the backend team together with Özgür. Throughout this milestone interval, I was responsible for **implementing and maintaining backend functionalities**, **fixing logic-level bugs**, **improving endpoint correctness**, and **ensuring unit test completeness across recipes and ingredients**. Beyond backend development, I took an active role in **planning the second milestone roadmap**, **monitoring team progress**, and **ensuring alignment across subgroups**. I also consistently **reviewed pending issues**, **guided teammates on missing tasks**, and **supported documentation efforts** such as milestone deliverables, weekly efforts, and unit test coverage summaries.

#### **Main contributions**
During this interval, I focused **heavily on strengthening backend functionality and stability**. I **implemented and also made many improvements to the meal planner endpoint**, including **allergen exclusion filter** so that the user can select non-allergenic recipes, **correct currency and pricing for recipes** handling using the preferred currency of the user so that all the recipe and ingredient prices are returned correctly, and **nutrition-based filtering** such as carb, fat, protein and calories, all of which were required for Milestone 2 correctness. I fixed several critical backend bugs involving **preferred currency** of the user, **cost-per-serving logic** for recipes, where we had problems regarding the correct fetching of the preferred currency and also some problems regarding both USD and TRY based saving into DB which caused many problems and then returned to only USD based saving of prices into DB, **analytics endpoint soft-delete** behavior which was caused since we use soft delete although a recipe or comment deletion occured we couldn't track it correctly, now checks deleted on column of them. Also, **recipe nutrition population** (carbs, protein, fat, calories) via LLM generated content, ensured their correctness and coherency across many ingredients, we didn't use any API or data scraping since we are directed in LLM mock data generation approach. I also introduced **comprehensive unit tests** for recipes and ingredients, including **all possible endpoints** from backend for apps recipes and ingredients, which together with contributions from Özgür, brought backend test coverage close to **100%**.

In addition, I created and maintained multiple non-code deliverables such as **meeting notes**, **weekly efforts**, **Lab reports**, **milestone planning documentation**, **MVP reports**, and **demo preparation documents**. I also **prepared mock data and cleaned the database** for Milestone 2, populated recipes and forum content in the production environment, and coordinated issue follow-ups and milestone readiness checks.

#### **Significant Issues**  
##### **Code-related**

1. **[BACKEND - Implement market based pricing for recipes]**[[Issue #419]](https://github.com/bounswe/bounswe2025group6/issues/419):

Implemented market-based pricing by extending the Ingredient model with price fields for A101, Migros, BIM, and Şok. The main challenge was handling ingredients used with inconsistent units (e.g., g, kg, tbsp, pieces, ml, cups). I solved this by grouping units into solids and liquids, defining a base unit and base quantity for each ingredient, and building a conversion system that normalizes any recipe unit to the ingredient’s base unit.

Recipe price is now calculated dynamically as:
(recipe_amount / ingredient_base_quantity) × base_price,
then aggregated for all four markets, also returning the cheapest market price.


2. **[BACKEND - Implement Meal Planner endpoints]** [[Issue #420]](https://github.com/bounswe/bounswe2025group6/issues/420)

Implemented the Meal Planner GET endpoint, enabling the Meal Planner page to return one recipe per meal (breakfast, lunch, dinner — at least one required).
The endpoint supports multiple filters such as allergens, nutrient limits (carbs, protein, fat, calories), cost, and preparation time.

After selecting the recipes, the endpoint generates a shopping list, summarizing ingredient quantities, total costs for all four markets, and identifying the best (cheapest) market.

The Meal Planner now serves as a single place for users to get optimized meal suggestions with full nutritional and pricing breakdown.

3. **[BACKEND - Implement ingredients nutrion info]** [[Issue #483]](https://github.com/bounswe/bounswe2025group6/issues/483)

Added carbohydrate, protein, and fat fields to the Ingredient model and implemented automatic nutrition calculation for recipes. Nutrition logic uses the same unit-normalization approach as pricing: every amount is converted to the ingredient’s base unit, and nutrition scales proportionally.

This allows recipe nutritional values to be computed accurately even when ingredients appear in different units (g, tbsp, ml, pieces). All totals now update automatically and appear in recipe responses.


##### **Non-code-related**

1. **[Prepare clean dataset and demo data]**[[Issue #586]](https://github.com/bounswe/bounswe2025group6/issues/586)

Created consistent and diverse example datasets, including recipes and forum objects, and coordinated mock data preparation for the milestone.

2. **[Backend tests coverage documentation]**[[Issue #551]](https://github.com/bounswe/bounswe2025group6/issues/551)

Contributed to documentation describing the completed unit tests and explaining why no additional tests were necessary. Discussed with TAs potential grading strategies based on normalized peer points, issue resolution times, and code contribution amounts. Provided a detailed explanation of the feedback we received from the Lecturer regarding unit tests during the lecture. We also highlighted that we already had nearly 100% coverage for the endpoints developed in 352; however, due to many recent changes, we only updated the existing tests.

3. **[Weekly efforts work]**[[Issue #598]](https://github.com/bounswe/bounswe2025group6/issues/598)

Contributed to writing weekly efforts week 9, ensuring all teammates submitted updates and maintaining consistency.

#### **Pull requests that I have created, merged, or reviewed**
##### **Created / Merged PRs**

- **Created:**[[PR #471]](https://github.com/bounswe/bounswe2025group6/pull/471)
Removed the default DRF throttle rate for production because it was blocking normal user activity and causing request failures.

- **Created:**[[PR #488]](https://github.com/bounswe/bounswe2025group6/pull/488)
Added the initial Meal Planner GET endpoint, supporting core filtering (nutrients, cost, time, allergens) and returning one recipe per meal type.

- **Created:**[[PR #504]](https://github.com/bounswe/bounswe2025group6/pull/504)
Resolved a merge mistake that caused inconsistencies in main, restoring the correct backend state.

- **Created:**[[PR #519]](https://github.com/bounswe/bounswe2025group6/pull/519)
Added full unit test coverage for recipes and ingredients, verifying price calculations, nutrition aggregation, and dietary/measurement logic.

- **Created:**[[PR #521]](https://github.com/bounswe/bounswe2025group6/pull/521)
Corrected the calculation so cost-per-serving respects the user’s preferred currency and does not mix USD/TRY at storage time.

- **Created:**[[PR #533]](https://github.com/bounswe/bounswe2025group6/pull/533)
Updated the analytics endpoint to correctly include soft-deleted objects, fixing inaccurate usage statistics.

- **Created:**[[PR #580]](https://github.com/bounswe/bounswe2025group6/pull/580)
Added dynamic currency conversion for the Meal Planner so prices return in USD or TRY based on user preference.

- **Created:**[[PR #590]](https://github.com/bounswe/bounswe2025group6/pull/590)
Implemented allergen filtering so users can exclude recipes containing specific allergens.

- **Created:**[[PR #595]](https://github.com/bounswe/bounswe2025group6/pull/595)
Added automatic nutrition aggregation for recipes, enabling filtering by carbs, protein, fat, and calories.

- **Created:**[[PR #600]](https://github.com/bounswe/bounswe2025group6/pull/600)
Standardized all ingredient and recipe cost storage to USD and ensured consistent conversion when returning values to the user.

##### **Reviewed PRs**

- **Reviewed:**[[PR #496]](https://github.com/bounswe/bounswe2025group6/pull/496)
Reviewed updates to RecipeRatingSerializer and new dietitian health ratings logic. Checked correctness of serializer changes and data handling.

- **Reviewed:**[[PR #500]](https://github.com/bounswe/bounswe2025group6/pull/500)
Reviewed backend fix for dietitian health rating calculation. Verified accuracy and documentation updates.

- **Reviewed:**[[PR #518]](https://github.com/bounswe/bounswe2025group6/pull/518)
Reviewed user recipe count endpoint and badge logic. Confirmed badge assignments were calculated correctly.

- **Reviewed:**[[PR #536]](https://github.com/bounswe/bounswe2025group6/pull/536)
Reviewed backend endpoint for unbookmarking and login security fixes. Verified security improvements and correct functionality.

- **Reviewed:**[[PR #566]](https://github.com/bounswe/bounswe2025group6/pull/566)
Reviewed fixes to ingredient base unit and price display. Checked calculations and unit consistency.

- **Reviewed:**[[PR #568]](https://github.com/bounswe/bounswe2025group6/pull/568)
Reviewed mock data additions and frontend fixes for ingredient pagination and allergen display. Ensured functionality worked as intended.

- **Reviewed:**[[PR #579]](https://github.com/bounswe/bounswe2025group6/pull/579)
Reviewed fixes for allergen display and filter buttons. Confirmed correct behavior and visual consistency.

- **Reviewed:**[[PR #583]](https://github.com/bounswe/bounswe2025group6/pull/583)
Reviewed profile and community page refresh. Verified layout, component styling, and interactivity improvements.

- **Reviewed:**[[PR #593]](https://github.com/bounswe/bounswe2025group6/pull/593)
Reviewed multiple high-priority frontend bug fixes, ensuring all critical issues were resolved and UI remained stable.

- **Reviewed:**[[PR #602]](https://github.com/bounswe/bounswe2025group6/pull/602)
Reviewed changes switching meal planner filtering to static mode. Confirmed filters work correctly with backend integration.

- **Reviewed:**[[PR #604]](https://github.com/bounswe/bounswe2025group6/pull/604)
Reviewed dashboard and analytics frontend improvements. Checked for correct visualization, responsive layout, and functionality.

- **Reviewed:**[[PR #606]](https://github.com/bounswe/bounswe2025group6/pull/606)
Reviewed backend testing and documentation improvements. Verified tests were complete and coverage updates were accurate.

- **Reviewed:**[[PR #612]](https://github.com/bounswe/bounswe2025group6/pull/612)
Reviewed medium-priority frontend bug fixes for UI/UX consistency. Ensured changes align with design and do not break other features.

- **Reviewed:**[[PR #634]](https://github.com/bounswe/bounswe2025group6/pull/634)
Reviewed frontend test and UI hotfixes. Verified that urgent issues were fixed and all changes passed tests.

##### **Conflicts**

Since we were only 2 people with Özgür and developed in our own times, no major merge conflicts occurred. Minor inconsistencies such as outdated branches or dependency mismatches were resolved through communication via WP and merging with updated main before final merge. Since we had clear task division and communicated frequently, no significant conflicts arose and handled everything with basically merging the latest version of main before starting to develop a new feature and also before creating a PR (which was almost never needed since we communicated frequently and divided tasks into non-overlapping time slots).

#### **Additional Information**

- I contributed extensively to non-development tasks during this milestone interval. These included:

    - Writing portions of Lab 5: MVP Implementation & Planning, including the Lessons Learned, mitigation strategies, and instructor feedback sections.

    - Preparing backend summaries for the unit test coverage documentation and communicating test status to TAs. Also, possible grading actions for the lecture, such as peer grading based on normalized points from team members, also looking at the average issue closing times and code contribution amounts besides deatiled issue and PR descriptions. Also suggested we can check the comments on some of the issues to track if another person besides the assignee and reviewer contributed to the solution.

    - Drafting and reviewing Milestone 2 Demo Preparation content and documenting the demo data strategy.

    - Populating production and demo databases with recipes, comments, ratings, and forum posts; coordinating automated recipe population using internal scripts.

- Continuously monitoring team progress, reminding assignees about pending tasks, organizing milestone work, and ensuring all backend development was completed early enough to unblock other teams.

- Supporting cross-team communication and making sure the backend remained stable and ready for Milestone 2.

- Additionally, I served as one of the presenters for Milestone 2 together with Talha. I prepared and played the role of Zeynep Türker (Kevin Türker’s mother) in the demo scenario. I wrote the character script, acted as a real end-user receiving a recipe list and shopping list from Kevin, explored and commented on recipes, and demonstrated the newly added features through natural user interactions instead of announcing them as scripted items. This helped showcase the system in a fluent, realistic, and story-driven way during the presentation.

---

### Özgür Savaşcıoğlu
**Responsibilities:** I was a member of the backend team along with Celil and Cem. Cem was responsible for deployment related tasks. Celil and I were responsible for implementing and maintaining the backend functionalities of the project. Since we have a relatively small backend team, we had a higher workload compared to other teams.

**Main Contributions:** My main contributions were centered around backend development. These included implementing comprehensive unit tests and the required documentation, developing the badge system and user recipe count functionality, implementing the unbookmark feature, and adding the health rating calculation. I also fixed several bugs such as the deleted-user login issue and the health rating calculation error.

In addition to coding tasks, I contributed to maintaining and updating documentation such as lab reports, weekly effort logs, and wiki pages. I also actively participated in milestone planning and reviewed backend-related pull requests.


**Significant Issues:**
#### Code-related Issues:
- [BACKEND: Enhance Testing Coverage and Documentation] [[Issue #605](https://github.com/bounswe/bounswe2025group6/issues/605)] - I added integration tests for backend including edge cases. Also added edge case tests for the endpoints I created before. In addition, I created a detailed documentation for the backend test coverage.
- [BACKEND: Add User Recipe Count Endpoint with Badge System] [[Issue #517](https://github.com/bounswe/bounswe2025group6/issues/517)] - Added a user recipe count endpoint to implement the user badge system
- [BACKEND] Update RecipeRatingSerializer and Implement Dietitian Health Ratings] [[Issue #495](https://github.com/bounswe/bounswe2025group6/issues/495)] - I updated the recipe rating serializer and implemented dietitian health ratings
#### Non-code-related Issues:
- [Write Lab 6 Report] [[Issue #561](https://github.com/bounswe/bounswe2025group6/issues/561)] - I have written the report of lab session 6 for our team

**Pull Requests:**
- Created: [[PR #641](https://github.com/bounswe/bounswe2025group6/pull/641)] - [BACKEND: Missing Testing Documentation Added ]
- Created: [[PR #606](https://github.com/bounswe/bounswe2025group6/pull/606)] - [BACKEND: Enhance Testing Coverage and Documentation]
- Created: [[PR #536](https://github.com/bounswe/bounswe2025group6/pull/536)] - [BACKEND: Add Unbookmark Endpoint and Fix Login Security]
- Created: [[PR #518](https://github.com/bounswe/bounswe2025group6/pull/518)] - [BACKEND: Add User Recipe Count Endpoint with Badge System]
- Created: [[PR #500](https://github.com/bounswe/bounswe2025group6/pull/500)] - [BACKEND: Fix Health Rating Calculation]
- Created: [[PR #496](https://github.com/bounswe/bounswe2025group6/pull/496)] - [[BACKEND] Update RecipeRatingSerializer and Add Dietitian Health Ratings ]


- Reviewed [PR #595 – BACKEND - Fix nutrient info filters on meal planner by Celil](https://github.com/bounswe/bounswe2025group6/pull/595)
- Reviewed [PR #533 – BACKEND - Fix analytics endpoint counting soft deletes by Celil](https://github.com/bounswe/bounswe2025group6/pull/533)
- Reviewed [PR #521 – BACKEND: Incorrect Cost Per Serving Logic Fix by Celil](https://github.com/bounswe/bounswe2025group6/pull/521)
- Reviewed [PR #519 – BACKEND: Update Unit Tests by Celil](https://github.com/bounswe/bounswe2025group6/pull/519)
- Reviewed [PR #504 – Meal Planner Endpoint by Celil](https://github.com/bounswe/bounswe2025group6/pull/504)
- Reviewed [PR #485 – Ingredient nutrion info by Celil](https://github.com/bounswe/bounswe2025group6/pull/485)
- Reviewed [PR #482 – Ingredient Prices by Celil](https://github.com/bounswe/bounswe2025group6/pull/482)
**Conflicts and Resolutions:**
No major conflicts occurred during merges. Minor merge issues related to dependency synchronization were resolved through communication with the backend teammate.
---

## Pre-release Software

### Release Information
- **Release Name:** 0.2.0-beta
- **Tag Name:** customer-milestone-2_cmpe451-fall2025
- **Release Description:** [Brief description of requirements covered in this milestone]

### Dockerized Applications

#### Web Application
**Docker Configuration:**
- `docker-compose.yml` provided in project root
- `.env.example` file with all required environment variables
- Clear instructions in README.md for development and production setup

#### Mobile Application  
**Docker Configuration:**
- Dedicated Dockerfile for mobile application build
- `.env.example` file for mobile-specific environment variables
- Build instructions for both development and production

### Deployment Instructions

#### Prerequisites
- Docker and Docker Compose installed
- [Any other system requirements]

#### Quick Start
```bash
# Clone repository
git clone [repository-url]
cd [project-directory]

# Copy environment configuration
cp .env.example .env

# Start all services
docker-compose up -d

# Access applications
# Web: http://localhost:3000
# API: http://localhost:8000
```

#### Detailed Setup
*[Link to comprehensive setup documentation in README.md]*

### Demo Preparation
- [List of features ready for demonstration]
- [Known limitations or mock data usage]
- [Demo scenario overview]

---

## Appendices

### A. Meeting Notes Links
- [Link to all weekly meeting notes for the milestone period]
- [Link to subgroup meeting notes]
- [Link to customer feedback sessions]

### B. Technical Documentation
- [Link to API documentation updates]
- [Link to database schema changes]
- [Link to deployment guides]

### C. Testing Documentation
- [Link to test reports]
- [Link to coverage reports]
- [Link to testing strategy documents]

---

*Report prepared by: [Team Name/Members]*  
*Date: [Submission Date]*  
*Version: 0.2.0-beta*
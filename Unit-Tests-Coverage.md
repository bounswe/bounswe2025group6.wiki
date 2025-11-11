---

# **BACKEND**

## **Brief Introduction:**

- Although we were recently assigned the task of updating unit tests for all subgroups, during the first milestone the frontend and mobile teams had difficulty meeting their deadlines. To prevent the same issue from happening again, we decided to complete all backend tasks as early as possible this time.

- As a result, most of the endpoints were developed and updated within the first week of the first milestone. Since then, we have completed the remaining endpoints and fixed several bugs reported by the mobile and frontend teams.
   
- After finishing all backend tasks and being assigned the unit test updates last week, we created several backend unit test issues to ensure full coverage for the newly implemented endpoints, as well as for areas where entities and models had been updated but tests were lagging behind. Therefore, last week, Celil and Özgür completed the backend unit tests. Hence in this document we will briefly mention our backend unit test status and also link some of the PRs that contributed to unit tests.
 
- We need to acknowledge the fact that although we had a strict policy that we write unit tests after updating any part of the code, we couldn’t follow this policy due to insufficient time. Hence we introduced some main PRs introducing main updates to unit tests, such as PR #519. Here you can find our PR template, including some boxes that the assignee also introduced unit tests regarding his updates:
    - https://github.com/bounswe/bounswe2025group6/blob/main/.github/pull_request_template.md

### 451 Unit Test Related PRs

#### Celil (451)
* [PR 521](https://github.com/bounswe/bounswe2025group6/pull/521): PR related to incorrect assignment of cost per serving field due to user preferred currency. Also included tests regarding ingredients model and serializers, also unit tests for recipes.
* [PR 519](https://github.com/bounswe/bounswe2025group6/pull/519): One of the most focused and detailed PRs regarding unit tests updates with all changes that are introduced in 451 after.

#### Celil (352)
* [PR 221](https://github.com/bounswe/bounswe2025group6/pull/221) Adding community forum page posts and comments features and also their unit tests

#### Özgür (451)
* [BACKEND: Add Unbookmark Endpoint and Fix Login Security](https://github.com/bounswe/bounswe2025group6/pull/536) (PR 536)
* [BACKEND: Add User Recipe Count Endpoint with Badge System](https://github.com/bounswe/bounswe2025group6/pull/518) (PR 518)

#### Özgür (352)
* [Integrate Wikidata API and Fix Recipe Rating Systems Inconsistencies](https://github.com/bounswe/bounswe2025group6/pull/240) (PR 240)
* [Recipe Ratings API Endpoints Implementation](https://github.com/bounswe/bounswe2025group6/pull/232) (PR 232)

---

# **MOBILE**

Our tests were already adequate and have high coverage (~90 percent). Therefore, in the lab, we focused on old, broken tests after changes were made in CMPE451. We fixed 8 test files, increased their coverage, and added 4 scenario-specific tests. Now, all of our tests are running successfully. Here are the related issues and PRs made during the lab session:

**Ali:**
- Issue: https://github.com/bounswe/bounswe2025group6/issues/553
- Related PR: https://github.com/bounswe/bounswe2025group6/pull/554

**Seyit:**
- Issue: https://github.com/bounswe/bounswe2025group6/issues/555
- Related PR: https://github.com/bounswe/bounswe2025group6/pull/557

**Muhammed:**
- Issue: https://github.com/bounswe/bounswe2025group6/issues/556
- Related PR: https://github.com/bounswe/bounswe2025group6/pull/559

**Talha:**
- Issue: https://github.com/bounswe/bounswe2025group6/issues/558
- Related PR: https://github.com/bounswe/bounswe2025group6/pull/560

---

# **FRONTEND**

We implemented some unit tests for different pages and also added selenium end-to-end tests. Here are the related issues and PRs made during the lab session:

**Ahmet Hacıoğlu:**
- Issue: https://github.com/bounswe/bounswe2025group6/issues/546
- Related PR: https://github.com/bounswe/bounswe2025group6/pull/550

**Ahmet Selçuk Ersoy:**
- Issue: https://github.com/bounswe/bounswe2025group6/issues/547
- Related PR: https://github.com/bounswe/bounswe2025group6/pull/549
- Description: Frontend unit tests for DashboardPage and HomePage with testHelpers utilities. Includes tests for component rendering, user interactions, authentication flows, and error handling.

**Bahadır:**
- Issue: https://github.com/bounswe/bounswe2025group6/issues/548
- Related PR: https://github.com/bounswe/bounswe2025group6/pull/552

**Taha Ensar Kukul:**
- Issue: https://github.com/bounswe/bounswe2025group6/issues/545
- Related PR: https://github.com/bounswe/bounswe2025group6/pull/564
- Description: Selenium setup is completed. Frontend E2E test for authentication using selenium is added. 



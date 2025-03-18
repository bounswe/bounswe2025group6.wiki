# Meeting 7

**Date:** 17-03-2025  
**Location:** Google Meet  
**Note Taker:** Özgür Savaşçıoğlu

**Participants:**
- [x] Ali Gökçek  
- [ ] Ahmet Hacıoğlu  
- [x] Bahadır Demirel  
- [ ] Celil Özkan  
- [x] Cem Sarpkaya  
- [x] Muhammed Ekinci  
- [x] Özgür Savaşçıoğlu  
- [x] Selçuk Ersoy  
- [x] Seyit Mustafa Demir

---

## Agenda
- Review the sequence diagrams and the class diagram

---

## Discussion
-   We have reviewed all sequence diagrams one by one. With this approach, everyone who attended the meeting improved their diagram modeling skills and discussed the weak points of their diagrams. As follows:
-   The sequence diagrams were reviewed one by one. Key discussion points included:
    
    -   The structure of the sequence diagrams, specifically how to represent actors and their interactions with actor-related class methods.
    -   Identifying gaps between the sequence diagrams and existing class methods. We decided to revise/add the following methods (Assigned to Özgür):
        -   **deleteRecipeComment()** – to be added
        -   **deleteDiscussionComment()** – to be added
        -   Modify the parameters of the **askQuestion()** method in the **RegisteredUser** class
        -   Remove the **tags** attribute in the **Question** class
        -   Remove the duplicate **askQuestion()** method in the **Question** class
    -   **Database Requests:** After discussion, the team decided to further research how to represent database-related requests in the sequence diagram. Key questions to clarify:
        -   Should database call methods be explicitly reflected in the class diagram?
        -   Can we assume that existing class methods inherently make database requests, or should we define dedicated methods for this purpose?
        -   We agreed to consult the professor for clarification. (Assigned to Cem)
    -   **Search/Filter Functionality:** We decided to revise the class diagram to reintroduce the **SearchSystem** class (previously removed) and incorporate search/filter methods into the relevant existing classes in our database. (Assigned to Seyit)
-   The team reiterated the importance of active participation in reviewing the **Class Diagram Design, Use Case Diagram Design, and Sequence Diagram Design.**
-   By reviewing all sequence diagrams and comparing them with the sequence diagram completed in the lecture by Emin Arayıcı, we evaluated our work against best practices.
-   This two-hour discussion was highly beneficial for team members in terms of improving their sequence diagram writing skills.

---

## Action Items

| # | Details                                                                                             | Assignee(s) | Reviewer(s) | Due    | Issue Link |
|---|-----------------------------------------------------------------------------------------------------|-------------|-------------|--------|------------|
| 1 | Update Class Diagrams | Özgür, Seyit           | TBD         | TBD    | TBD        |
| 2 | Update Sequence Diagrams | Ali, Selçuk, Cem            | TBD         | TBD    | TBD        |
| 3 | Consult the professor for clarification about the Database Requests  | Cem            | TBD         | TBD    | TBD        |

---

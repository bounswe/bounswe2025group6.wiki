# Backend Subgroup Meeting 2

**Date:** 01-05-2025  
**Location:** Google Meet  
**Note Taker:** Celil Özkan  

**Participants:**
- [x] Celil Özkan  
- [ ] Cem Sarpkaya  
- [x] Özgür Savaşçıoğlu  

---

## Agenda
- Review of the draft endpoint documentation  
- Planning documentation strategy per endpoint  
- Endpoint implementation planning (auth & recipe)  
- Coordination with frontend  

---

## Discussion
1. **Endpoint Documentation Review:**
   - The team reviewed the draft API documentation and identified several issues.
   - Fixing the current draft would require significant effort and might lead to inconsistencies.
   - Therefore, the team decided to **keep the document as is** for now and update it **after all endpoints have been implemented**.

2. **Documentation Strategy:**
   - Endpoint-specific documentation will be added directly under:  
     `backend/fithub/api_documentations/`
   - This approach allows each developer to write clear, contextual documentation while implementing each endpoint.

3. **Endpoint Implementation Plan:**
   - The team will implement **all authentication endpoints** and the **recipe endpoint** by **Sunday (05.05.2025)**.
   - This development phase will focus on correctness and functionality.

4. **Backend–Frontend Coordination:**
   - The backend team has requested clarification from the frontend on **how photo uploads will be handled**:
     - Will the frontend upload directly to S3 and provide a URL?
     - Or will the frontend send the image file/data for the backend to upload?

5. **Task Assignment:**
   - **Özgür** will handle the **login-related endpoints**.
   - **Celil** will be responsible for writing the **recipe-related endpoints**.

---

## Action Items

| # | Details                                              | Assignee(s)             | Reviewer(s) | Due        | Issue Link |
|---|------------------------------------------------------|-------------------------|-------------|------------|------------|
| 1 | Document implemented endpoints in dedicated folder   | All backend members     | TBD         | Ongoing    | TBD        |
| 2 | Implement all auth and recipe endpoints              | All backend members     | TBD         | 05.05.2025 | TBD        |
| 3 | Clarify photo upload flow with frontend team         | Özgür                   | TBD         | ASAP       | TBD        |

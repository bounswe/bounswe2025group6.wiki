# Meeting 1 - Frontend Subgroup - 24.05.2025

**Date**: 24.05.2025  
**Location**: Google Meet  
**Note taker**: @ekincimuhammed

### ✅ Participants:
- [x] Muhammed 
- [x] Bahadır
- [x] Ahmet
- [x] Selçuk

---

## 🗓️ Agenda
- Kickoff frontend development plan
- Investigate backend endpoints and capabilities
- Define integration approach and responsibilities

---

## 💬 Discussion
- Team reviewed the available **backend Swagger docs** and discussed viable endpoints for initial features.
- Backend endpoints for authentication, recipe, community (forum), and ingredient services were validated.
- Agreed to use Axios services per feature domain (e.g., `authService.js`, `communityService.js`).
- Discussed creating a flexible `AuthContext` for auth logic reuse across login/register/forgot-password.
- Planned to keep mock data temporarily but replace it with backend responses once the services are tested.

---

## ✅ Action Items

| # | Details | Assignee(s) | Reviewer(s) | Due | Issue |
| - | ------- | ----------- | ----------- | --- | ----- |
| 1 | Investigate forget-password flow backend | @ekincimuhammed | @bahadirdemirel | 09.05.2025 | #TBD |
| 2 | Review all endpoints exposed for forum and posts | @ahmeterthacioglu | @ahmetselcukersoy | 09.05.2025 | #TBD |
| 3 | Design integration approach for modular service layers | @bahadirdemirel | @ekincimuhammed | 09.05.2025 | #TBD |
| 4 | Draft and finalize feature assignments | @ekincimuhammed | all | 09.05.2025 | #TBD |

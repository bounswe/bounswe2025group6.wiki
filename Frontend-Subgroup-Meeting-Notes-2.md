# Meeting 2 - Frontend Subgroup - 05.05.2025

**Date**: 05.05.2025  
**Location**: Google Meet  
**Note taker**: Muhammed

### ✅ Participants:
- [x] Muhammed
- [x] Bahadır 
- [x] Ahmet 
- [x] Selçuk

---

## 🗓️ Agenda
- Finalize feature breakdown
- Assign developers to pages/modules
- Discuss expected flows for each feature
- Define PR expectations and review rotation

---

## 💬 Discussion
- **Muhammed** will focus on authentication: login, register, and 6-digit forget-password flow
- **Ahmet** will develop the community forum: post listing, detail view, and user profiles
- **Bahadır** will implement the recipe listing and creation components
- **Selçuk** will handle ingredient listing, filtering, and integration with recipe creation
- All features must use real data from the backend—mock data will be phased out
- Each service will have its own axios-based file (e.g., `communityService.js`, `recipeService.js`)
- Agreed to follow modular, context-based state management for shared auth/session logic

---

## ✅ Feature Assignments

| Feature            | Assigned           | Reviewer               | API Endpoint Area        |
|-------------------|---------------------|------------------------|--------------------------|
| Login/Register     | @ekincimuhammed     | @ahmeterthacioglu      | `/api/login`, `/api/register` |
| Forum              | @ahmeterthacioglu   | @ahmetselcukersoy      | `/api/posts`, `/api/comments` |
| Recipes            | @bahadirdemirel     | @ekincimuhammed        | `/api/recipes` |
| Ingredients        | @ahmetselcukersoy   | @bahadirdemirel        | `/api/ingredients` |

---



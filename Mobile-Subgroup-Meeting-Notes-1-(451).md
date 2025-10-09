# Mobile Meeting Notes 1

**Date:** [08.10.2025]  
**Participants:** 
- [x] Muhammed Ekinci
- [x] Ali Gökçek
- [x] Talha Özdoğan
- [x] Seyit Mustafa Demir


## Notes & Clarifications
- These meeting notes cover the features to implement for Milestone 1. After Thursday’s discussion, we will construct a new roadmap for the Q/A and Meal Planner functionalities to be addressed in the upcoming milestones. For this meeting, we focused only on the current issues and pending requirements relevant at this stage.
- Muhammed and Talha will learn about Flutter and set up their mobile development environments, as they have recently joined the mobile development group.


---

##  Not Implemented Requirements
- Color-blind mode
- Language support for Turkish / English
- Currency preference
- Report functionality
- Reporting comments/recipes

---

#  Action Items / Features to Implement 

###  Ali
- **1.1.2.18** Registered users shall be able to provide their date of birth.  
- **1.1.2.19** Registered users shall be able to provide their nationality, or choose not to disclose it by selecting the “Do not specify” option.  
- **1.1.2.20** Registered users shall be able to report harmful comments (e.g. spam, profanity, harassment). (Community page)  
- **1.2.5.1** The system shall provide a flag system for each page, with accessible controls and four flag types—Inappropriate, Spam, Copyright, Incorrect Data—creating review queue entries (Open, In Review, Resolved), aligned with community moderation. (Check with Seyit)

---

###  Seyit
- **1.1.2.15** Registered users shall be able to select their preferred date format (e.g. DD/MM/YYYY, MM/DD/YYYY).  
- **1.1.2.16** Registered users shall be able to select their preferred number format (e.g. decimal separator, thousands grouping).  
- **1.1.2.20** Registered users shall be able to report harmful comments (e.g. spam, profanity, harassment). (Recipe)  
- **1.1.2.10** Registered users shall be able to permanently delete their account through account settings.

---

###  Muhammed
- **1.1.2.13** Registered users shall be able to specify accessibility-related needs/disabilities (e.g. color blindness, blindness, etc.).  
- **2.4.2** The system shall maintain a minimum color contrast ratio of 4.5:1 for normal text and 3:1 for large text.

---

###  Talha
- **1.1.2.14** Registered users shall be able to select their preferred application language(s).  
- **2.5.2** The system shall render both left-to-right (LTR) and right-to-left (RTL) text without layout corruption or visual artifacts.  
- **1.1.2.17** Registered users shall be able to select their preferred currency.  
- **2.7.1** The system codebase shall maintain a minimum of 70% test coverage. (Look with Muhammed)

---

###  General / To Be Discussed Thursday
- **1.1.2.21** Registered users may be able to appeal (object to) a ban imposed on their account, with the appeal addressed by an administrator.  
- **Date Format Decision:** Determine format (e.g., “15 July” vs “01.10”).  
- **1.1.2.13** To be discussed.  
- **1.2.3** Section to be trimmed.  
- **1.1.2.10** Registered users shall be able to permanently delete their account through account settings.  
- **1.1.2.5** Registered users shall be able to update their email address. *(Should be removed)*  
- **2.2.2** Access to user information should be protected by a secure authentication method (e.g., multi-factor authentication).  
- **2.2.10** The system shall implement session timeout after 30 minutes of inactivity. *(Token should reset like Binance; require re-login after 5 days)*  
- **2.2.11** The system shall anonymize or pseudonymize user data when used for analytics or reporting purposes.  
- **2.2.13** Failed login attempts shall be limited to 5 attempts per 15 minutes with temporary account lockout. *(Backend note to be added)*  
- **2.4.5** The system shall be compatible with major assistive technologies including screen readers (JAWS, NVDA, VoiceOver).

# Meeting Notes 

**Date:** 09.10.2025  
**Location:** Google Meets
**Note taker:** Ahmet Ertuğrul Hacıoğlu


## Participants
- @ahmeterthacioglu (Ahmet Hacıoğlu)
- @bahadirdemirel (Bahadir Demirel)
- @celilozkan (Celil Özkan)
- @ekincimuhammed (Muhammed Ekinci) - Meeting Organizer
- @ozgursavascioglu (Özgür Savaşçıoğlu)
- @ahmetselcukersoy (Selçuk)
- @seyitmustafademir (Seyit Mustafa Demir)
- @tahaensarkukul (Taha Ensar Kukul)
- @talhaozdogan (Talha Özdoğan)

---

## Requirements Review Discussion

### General
- Reviewed and discussed all updated requirements during the meeting
- Organized discussion around requirement revisions

---

## User Account & Moderation

### 1.1.2.21 - Ban Appeal Process
**Decision:**
- When a user is banned by admin, NO email notification will be sent
- User will be banned without prior warning
- **Removed requirement 1.1.2.21** regarding ban appeals via email

### Account vs Content Removal
**Decision:**
- Remove individual posts instead of entire accounts
- No email notification will be sent for post removal

---

## Profile & Preferences

### 1.1.2.15 - Date Format Selection
**Decision:**
- Date format should be user-selectable, NOT automatically based on language
- Options: DD/MM/YYYY or MM/DD/YYYY
- System will display dates according to user's parameter/preference

### 1.1.2.5 - Email Update
**Decision:**
- Email update feature is NOT needed
- Remove this requirement

---

## Accessibility Features

### 1.1.2.13 - Color Blindness
**Implementation:**
- Increase color contrast throughout the application
- Adjust color schemes to be accessible for color-blind users

### 1.1.2.13 - Blindness Support
**Implementation approach:**
- Site should be text-based generally
- Add alt text descriptions to all photos
- **Clarification:** We are NOT responsible for reading all text aloud
- Adding text alternatives is sufficient
- **Recipe images:** Alt text will be set directly as the recipe name

---

## Community & Recipe Features

### 1.2.3 - Community Recipe Sharing
- Reviewed and checked section, no need to change

### Home Cook Badge Requirements
**Clarification:**
- User receives Home Cook badge when a dietitian approves 5 of their recipes
- 5 recipe approvals required for badge

---

## Authentication & Security

### Multi-Factor Authentication
**New requirement:**
- Add multi-factor authentication option to login screen

### 2.2.10 - Session Timeout
- After 30 minutes of inactivity, session expires
- User must login again after session timeout

### 2.2.13 - Failed Login Attempts
**Backend implementation:**
- Track 5 failed login requests
- After 5 failed attempts, block the next login attempt
- Display warning message to user
- Backend must handle blocking logic and send appropriate response

---

## Privacy & Data Protection

### 2.2.11 - Data Anonymization
**Status:** No changes needed - already implemented correctly

**Current implementation:**
- System already anonymizes user data for analytics
- Example: In likes, we don't show who liked, only the total count
- Complies with KVKK (Turkish data protection law)

**Additional feature:**
- Create separate endpoint for frontend to fetch dashboard data
- Use PyChart for data visualization
- **Visualization examples:**
  - 15 recipes, 26 ingredients
  - If not timestamp-based, use stack bar charts showing recipe counts
  - Organize by month/pay period

---

## Technical Implementation

### Image Storage
**Decision:**
- Photos will be stored as binary data in the database initially

---

## Milestone Planning

### Backend Subgroup Meeting Organization
- Backend meeting notes will be organized by milestones (similar to other teams)

### Milestone Priorities

**Milestone 1:**
- Admin features implementation

**Milestone 2:**
- Q&A page (will be completed first)
- Meal planner initial implementation begins

### Roadmap
- A detailed roadmap will be created for implementation phases

---

## Action Items

### Frontend Team
- [ ] Implement color contrast improvements
- [ ] Add alt text to all recipe images
- [ ] Implement date format selector in user profile
- [ ] Add multi-factor authentication UI
- [ ] Implement session timeout handling
- [ ] Add login attempt warning messages

### Backend Team
- [ ] Remove requirement 1.1.2.21 and 1.1.2.5 from documentation
- [ ] Implement failed login attempt tracking
- [ ] Set up image storage as binary in database
- [ ] Create dashboard data endpoint for analytics visualization
- [ ] Organize meeting notes by milestones




# Requirements Update Meeting Notes

**Date:** [05.10.2025]  
**Participants:** 
- [x] Ahmet Ertuğrul Hacıoğlu
- [x] Bahadır Demirel
- [x] Taha Ensar Kukul
- [x] Ahmet Selçuk Ersoy

---

## Milestone Planning

### Milestone 1 (Priority Features)
- Preferred language selection
- Date format selection
- Currency format selection
- Session timeout warning message or redirect to login page
  - **Note:** Backend response format to be discussed
- Login security attempt failure message
  - **Note:** Backend response format to be discussed
- Home Cook, Experienced Cook, and Dietitian role implementation with badges
- Recipe image upload feature
  - **Note:** Storage solution to be discussed with backend
- User date of birth field
- User nationality field
- Create Q&A page

### Milestone 2 (Enhancement Features)
- Meal planning improvements
- Color blindness contrast fixes
- Activity tracking system
- Alt text for all media
- Screen reader handling

### Milestone 3 (Moderation & Admin Features)
- Report system implementation
  - Report button for recipes
  - Report button for forum posts
  - Report button for Q&A
  - Report options/categories
- Admin report management page
  - Report types display
  - Report status tracking

---

## Profile Management Updates

### Accessibility Features

**1.1.2.13 - Accessibility Needs Specification**
- Users can specify accessibility-related needs/disabilities (e.g., color blindness, blindness)
- **Implementation approach:**
  - Instead of special themes, adjust color contrast
  - Add icons alongside colors (e.g., checkmarks for success, X marks for errors)
  - Make interface usable for color-blind users
- Store accessibility preferences in user profile

### Internationalization Features

**1.1.2.14 - Language Selection**
- Users can select preferred language(s) using BCP 47 standard (en, tr)
- **Future consideration:** Arabic support would require right-to-left (RTL) text rendering

**1.1.2.15 - Date Format Selection**
- Users can select preferred date format OR it auto-adjusts based on language selection
- **Examples:**
  - Month names translate: August → Ağustos
  - Date format: DD/MM/YYYY vs MM/DD/YYYY
  - Currency formatting adapts to locale

### New Profile Fields

**1.1.2.18 - Date of Birth**
- Users can provide their date of birth

**1.1.2.19 - Nationality**
- Users can provide nationality (optional field)
- "Do not specify" option available
- **Purpose:** Recipe recommendations can be tailored to nationality/cultural preferences

### Content Moderation

**1.1.2.20 - Report Harmful Comments**
- Users can report harmful comments (spam, profanity, harassment)
- **Action required:**
  - Backend team needs to create endpoint
  - Discuss implementation details or create mockup first
- **Priority note:** Admin moderation system must be implemented before this feature

### Recipe Image Upload

**1.1.2.22 - User Recipe Image Upload**
- **HIGH PRIORITY:** Users can upload images for their recipes
- Currently using Wikidata images; need to change to user uploads
- **Implementation tasks:**
  - Add image upload component
  - Handle image preview
  - Add validation
- **To discuss with backend:** Storage solution

---

## User Types & Roles

### Home Cook Role (1.1.3.2.12)
- Currently not implemented
- Dietitian registration exists but doesn't have differentiated functionality yet
- **Consider:** Display user type (Home Cook) in forum posts as optional feature
- Users should be able to see role badges on profiles

---

## System Requirements Updates

### Budget Grocery (1.2.1)
- **Action:** Entire section should be reviewed/potentially deleted by system requirements team

### Q&A Page (1.2.2.2)
- Create dedicated Q&A page
- Dietitians must have visible verification badge
- Only dietitians can answer questions
- **Implementation process:**
  - Dietitians register with certificate
  - Certificate gets reviewed/verified by admin
  - Verified dietitians can answer questions

### Recipe Accessibility (1.2.3.7-1.2.3.8)
- Add alternative text for all media
- Support text, visual, and audio formats
- **Question to resolve:** For screen readers, what should be read aloud?
  - Dates?
  - Comments?
  - Recipe details?
  - All content?

### Activity Tracking (1.2.3.9-1.2.3.10)
- Track user statistics:
  - Number of posts created
  - Number of comments (sent/received)
  - Activity per user metrics
- Highlight positive contributions with badges/reactions
- Display user statistics on profile page

### Meal Planning (1.2.4)
- Current implementation is very basic
- **Action:** Needs significant improvement

### Administration (1.2.5)

**1.2.5.1 - Report System**
- Four report types with statuses (Open, In Review, Resolved)
- Need admin dashboard for report management
- Add remove buttons for community and Q&A content (admin only)

**1.2.5.3 - Account Deletion Warning**
- Add warning message for account deletion
- Must be in accessible and multilingual formats
- Display clear information about permanent data loss

---

## Non-Functional Requirements Updates

### Security

**2.2.10 - Session Timeout**
- Implement session timeout after 30 minutes of inactivity
- Show warning at 25 minutes (optional)
- Auto-redirect to login page at 30 minutes inactivity
- **Backend decision needed:** Two options:
  1. Do NOT use refresh tokens initially; let tokens expire
  2. Use refresh token approach
- When token expires (401 error), redirect to login page for re-authentication

**2.2.12 - Rate Limiting**
- Backend team to implement: 100 requests per hour per user
- Frontend should handle 429 error responses gracefully

**2.2.13 - Login Security**
- Limit failed login attempts: 5 attempts per 15 minutes
- Temporary account lockout after limit reached
- **Frontend task:** Add warning message for login attempt limits
- **Backend coordination needed:** Discuss response format for remaining attempts

### Accessibility

**2.4.2 - Color Contrast**
- Audit all colors for 4.5:1 contrast ratio (normal text)
- Audit all colors for 3:1 contrast ratio (large text)
- Update color palette if needed
- Test with contrast checking tools

**2.4.3 - Text Scaling**
- Test text scaling up to 200%
- Ensure no content overflow or loss
- Fix responsive layout issues

**2.4.5 - Assistive Technology**
- Must be compatible with screen readers (JAWS, NVDA, VoiceOver)
- Add descriptions/alt text to all images
- Integrate proper screen reader support with ARIA labels

### Internationalization

**2.5.5 - Multi-Script Text Rendering**
- **Question to resolve:** How to maintain readability when switching between different writing systems (Latin, Arabic, Cyrillic)?
- Research CSS logical properties
- Consider separate stylesheets for RTL languages

---

## Priority Action Items

### HIGH Priority
1. Implement user image upload for recipes (replace Wikidata integration)
2. Backend team - create content reporting endpoint
3. Session timeout and login security implementation

### MEDIUM Priority
1. Develop admin moderation dashboard
2. Implement Q&A page with dietitian verification
3. Improve meal planning page functionality
4. Implement role badges (Home Cook, Experienced Cook, Dietitian)

### LOW Priority
1. Determine screen reader content strategy
2. Advanced activity tracking features

---

## Action Items by Team

### Frontend Team ()
- [ ] Implement language, date, and currency format selectors
- [ ] Add session timeout warning/redirect (@kukul)
- [ ] Add login attempt warning message (@kukul)
- [ ] Create Q&A page UI
- [ ] Implement recipe image upload component
- [ ] Add date of birth and nationality fields to profile
- [ ] Implement role badges display
- [ ] Color contrast audit and fixes
- [ ] Test text scaling to 200%
- [ ] Add alt text to all images

### Discuss with Backend Team 
- [ ] Create content reporting endpoint
- [ ] Implement admin moderation system
- [ ] Decide on session management approach (refresh token or not)
- [ ] Implement rate limiting (100 req/hour/user)
- [ ] Implement login attempt tracking
- [ ] Create image upload/storage solution
- [ ] Implement Q&A endpoints
- [ ] Implement dietitian verification workflow
- [ ] Create activity tracking endpoints

### To Discuss (Full Team)
- [ ] Backend response format for session timeout
- [ ] Backend response format for login attempts
- [ ] Image storage solution (S3, local, CDN?)
- [ ] Screen reader content strategy
- [ ] Budget Grocery section future
- [ ] RTL language implementation approach

---

## Notes & Clarifications

- **Home Cook Role:** User can optionally display their role (Home Cook) in forum posts
- **Dietitian Verification:** Badge should be visible on Q&A answers to show verified status
- **Admin System:** Must be implemented before user reporting features
- **Wikidata Images:** Currently used, but HIGH PRIORITY to replace with user uploads
- **Meal Planning:** Current implementation is too basic and needs redesign
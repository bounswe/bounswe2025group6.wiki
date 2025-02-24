# CMPE 352 - Lecture Notes 2

Date: 20.2.2025

## 📚 Lecture Overview
This lecture covers team communication, GitHub usage, issue tracking, software project lifecycles, requirements engineering, and drafting software requirements specifications (SRS).

---

## 1. **Labels and Task Assignments**
- **Disadvantages of Assigning Tasks to Multiple People:**
  - Reduces accountability and responsibility.
  - Can create confusion regarding task ownership.
  - Slows down progress as multiple individuals may wait for each other.
- **Updates from Previous Week:**
  - The lecturer asked about updates made since the first lecture.
  - Tasks from the previous week included setting up GitHub pages, creating communication plans, and introducing oneself via issues.

---

## 2. **Meetings and Agendas**
- **Effective Meetings:**
  - It is a good idea to announce an agenda beforehand.
  - Helps participants prepare and contribute meaningfully.
- **Labeling for Meetings:**
  - A `meeting` label should be added to related issues.
  - Consider adding a `debugging` label to categorize debugging-related discussions.

---

## 3. **Issues, Labels, and Retrospectives**
- **Issues and Labels for Review:**
  - Labels help track priority, progress, and type of work.
  - Proper labeling improves issue review and follow-ups.
- **Retrospective at the End of a Sprint:**
  - Helps teams reflect on what went well and what needs improvement.

---

## 4. **Software Project Lifecycles**
- **Every project has a lifecycle:**
  - A successful product requires planning, designing, and managing its lifecycle effectively.
- **Requirement Analysis:**
  - Understanding what needs to be built before jumping into how to build it.
  - Software Requirement Specifications (SRS) are crucial for clarity and efficiency.
- **Deliverables:**
  - Clearly defined deliverables ensure progress tracking and quality assurance.

### Waterfall Model
- **Sequential phases:**
  - Requirements (Product Requirements Document)
  - Design (Software Architecture)
  - Implementation (Development)
  - Verification (Testing)
  - Maintenance
- **Why Waterfall Didn’t Work Well for Software Development:**
  - Does not allow going back to previous phases easily.
  - Changes late in development become costly.

### Iterative Development & Agile Methods
- **Iterative cycles allow gradual refinement.**
- **MVP (Minimum Viable Product) approach:**
  - Focuses on delivering a functional core product first.
- **Spiral Lifecycle:**
  - Repeated cycles of development until a deliverable product is reached.
- **Agile Development:**
  - More effective but requires discipline.
  - Increases awareness of development processes.
  - Works well for some teams but not all.

### Why is Deployment After Testing?
- Software development follows an iterative loop:
  - Plan → Analyze → Design → Implement → Test → Deploy → Gather Feedback.
  - Feedback loops from users help refine future development.
- Honest communication between teams and customers is essential.

---

## 5. **Important Questions Discussed**
- How to decide if a task has high priority?
- Why should all issues be assigned?
- Who assigns issues? Should I assign an issue to myself?

---

## 6. **Requirements Engineering**
- **Keyword: "What" vs. "How"**
  - Engineers often jump into solutions without fully understanding the problem.
  - Understanding requirements prevents wasted effort and incorrect implementations.
- **Stakeholder Communication:**
  - Users and developers may have different perspectives on software needs.
- **Illustration of Requirement Gathering:**
  - Customers have ideas but may not express them fully.
  - Developers need to ask the right questions to extract all relevant details.

### Example: Avatar Customization in a Virtual World
- Users may want:
  - Different avatar styles and physical features.
  - Animation customizations (e.g., flying pig with moving wings).
- Developers must ask:
  - What features can be customized?
  - How will these changes affect the application?
  - Will users need to pay for modifications?

### Functional vs. Non-Functional Requirements
- **Functional Requirements:**
  - Define system behavior from the user’s perspective.
  - Example: "User shall be able to log in using a GitHub account."
- **Non-Functional Requirements:**
  - Define system constraints (e.g., performance, accessibility, security).
  - Example: "System response time should not exceed 2 seconds."

### Types of Requirements
- **User Requirements:**
  - Written in natural language with diagrams for customers.
- **System Requirements:**
  - Detailed technical descriptions for developers.
- **Requirements Review Process:**
  - An independent reviewer should check for ambiguous language.
  - Requirements should be atomic, clear, and structured properly.

## 7. Writing Good Requirements
- **Avoid UI-Specific Details:**
  - Example of a bad requirement: "User shall log in by clicking an orange button."
  - UI details should be left to the design team.
  - Scrolling, buttons, colorings are all UI elements and shouldn't be in requirements.
- **Maintain Clarity and Structure:**
  - Well-defined requirements should neither be too specific nor too vague.
  - Use standard formats and enumeration (e.g., 1.1, 1.1.2) for easy tracking.
  - Helps reference requirements in issues and pull requests.

---


## 8. Use Cases vs. Scenarios
- **Use Cases**: Defines **interactions between actors and the system**.
- **Scenario**: A **real-life example** of how a user interacts with the system.


---


## 📝 **Action Items:**
- Draft the Software Requirements Specification (SRS).
- Develop requirement elicitation questions.
- Write detailed scenarios.
- Follow structured requirement documentation practices.

---

### ⚡ Quick Tips:
- **Write clear, atomic requirements.**
- **Use structured enumeration for traceability.**
- **Avoid unnecessary UI-specific details in requirements.**
- **Engage stakeholders with effective elicitation questions.**
- **Refine requirements iteratively to avoid wasted effort.**

---
- A link for this week's material: [Lecture 2 material](https://moodle.bogazici.edu.tr/pluginfile.php/1788446/mod_resource/content/1/Basic%20Lifecycle%20Concepts%20and%20Requirements%20Engineering%20%28first%20phase%29.pdf)
---

> Remember: "Good requirements lead to efficient development!" 😊

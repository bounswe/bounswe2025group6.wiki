# **2. Non-Functional Requirements**  

## **2.1 Performance and Responsiveness**  
- 2.1.1 The main website page shall load within 5 seconds.  
- 2.1.2 The mobile app shall launch within 5 seconds.  
- 2.1.3 The system shall be able to serve up to 1000 concurrent users.  
- 2.1.4 The system shall maintain responsive performance across different network conditions (3G, 4G, WiFi). *(Added for CMPE451)*
- 2.1.5 The system shall respond to user interactions within 1 second under normal load conditions. *(Added for CMPE451)*

## **2.2 Security and Privacy**  
- 2.2.1 Passwords shall have a minimum length of 8 characters, include at least one uppercase letter, one lowercase letter, and one number.  
- 2.2.2 The system shall encrypt sensitive data at rest using industry-standard encryption algorithms (SHA-256 or higher). *(Added for CMPE451)*
- 2.2.3 Access to user information should be able to be protected by a secure authentication method (e.g., multi-factor authentication).  
- 2.2.4 The system shall comply with applicable data protection regulations (e.g., GDPR, KVKK).  
- 2.2.5 The system shall securely remove all personal information from the platform's database upon account deletion to ensure user privacy.  
- 2.2.6 The system shall ensure that any shared content (such as recipes or meal plans) is deleted as part of the account deletion process.  
- 2.2.7 The system shall encrypt all sensitive data in transit using TLS(HTTPS) 1.3 or higher. *(Added for CMPE451)*
- 2.2.8 The system shall implement CSRF protection for all state-changing operations.
- 2.2.9 The system shall maintain audit logs with a minimum retention period of 1 year for compliance purposes. *(Added for CMPE451)*
- 2.2.10 The system shall implement session timeout after 30 minutes of inactivity. *(Added for CMPE451)*
- 2.2.11 The system shall anonymize or pseudonymize user data when used for analytics or reporting purposes. *(Added for CMPE451)*
- 2.2.12 API endpoints shall implement rate limiting (100 requests per hour per user) to prevent abuse.
- 2.2.13 Failed login attempts shall be limited to 5 attempts per 15 minutes with temporary account lockout.

## **2.3 Usability**  
- 2.3.1 The system shall be usable by individuals with varying levels of technical expertise, from novice to advanced users.
- 2.3.2 The system shall provide feedback to user actions within 1 second. *(Added for CMPE451)*


## **2.4 Accessibility (WCAG 2.1 AA Compliance)** *(New section added for CMPE451)*
- 2.4.1 The system shall conform to Web Content Accessibility Guidelines (WCAG) 2.1 Level AA standards.
- 2.4.2 The system shall maintain a minimum color contrast ratio of 4.5:1 for normal text and 3:1 for large text.
- 2.4.3 The system shall support text scaling up to 200% without loss of content or functionality.
- 2.4.4 The system shall be fully operable through keyboard interface without requiring specific timings for individual keystrokes.
- 2.4.5 The system shall be compatible with major assistive technologies including screen readers (JAWS, NVDA, VoiceOver).

## **2.5 Internationalization** *(New section added for CMPE451)*
- 2.5.1 The system shall support Unicode (UTF-8) encoding for all text content.
- 2.5.2 The system shall render both left-to-right (LTR) and right-to-left (RTL) text without layout corruption or visual artifacts.
- 2.5.3 The system shall conform to BCP 47 language tag standards for all language identifiers.
- 2.5.4 The system shall format all date, time, number, and currency displays according to ISO 8601, ISO 4217, and CLDR (Common Locale Data Repository) standards.
- 2.5.5 The system shall maintain text readability and UI element positioning when switching between different writing systems (Latin, Arabic, Cyrillic, etc.).

## **2.6 Interoperability** *(New section added for CMPE451)*
- 2.6.1 The system shall conform to Activity Streams 2.0 specification for representing user activities.
- 2.6.2 The system shall conform to RESTful API design principles using standard HTTP methods and status codes.
- 2.6.3 All data exports shall use standardized formats (JSON, JSON-LD, CSV) conforming to relevant specifications.
- 2.6.4 The system shall use standard media types (MIME types) for all content negotiation.

## **2.7 Maintainability** *(New section added for CMPE451)*
- 2.7.1 The system codebase shall maintain a minimum of 70% test coverage.
- 2.7.2 The system shall use semantic versioning for all API releases.
- 2.7.3 The system shall maintain comprehensive API documentation conforming to OpenAPI 3.0 specification.
- 2.7.4 The system shall log all errors and exceptions with its context for debugging.
- 2.7.5 The system architecture shall support horizontal scaling to accommodate increased user load.
- 2.7.6 The system shall maintain 99.5% uptime availability during business hours.
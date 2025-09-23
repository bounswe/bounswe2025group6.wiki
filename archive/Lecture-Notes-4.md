# CMPE 352 - Lecture Notes 4

Date: 6.3.2025

## **Topics Covered**
    
-   System Modeling and Perspectives
    
-   Unified Modeling Language (UML)
    
-   UML Diagrams and Their Categories
    

----------

## **1. Introduction**

After defining the software requirements, the next steps in development include:

1.  **Design** (Today’s focus)
    
2.  Testing
    
3.  Implementation
    

Jumping straight into coding without a well-thought-out design can lead to inefficiencies and issues in software development. A good design ensures clarity, maintainability, and scalability.

----------

## **2. System Modeling**

### **What is System Modeling?**

-   Abstract representation of a system, ignoring low-level details.
    
-   Helps in understanding functionality and behavior.
    
-   Different perspectives provide insights into various aspects of the system.
    
-   Used for communication with both **customers** and **development teams**.
    

### **Perspectives in System Modeling**

1.  **External Perspective** – Defines the system’s context and its interaction with external components.
    
2.  **Interaction Perspective** – Focuses on how the system interacts with users and other systems.
    
3.  **Structural Perspective** – Represents the system's organization and relationships between components.
    
4.  **Behavioral Perspective** – Depicts the system’s dynamic behavior and response to events.
    

**Example Case:**  _Proposal for Web (1989) by Tim Berners-Lee_

-   Addressed concerns like **security, surveillance, privacy, and content protection**.
    

----------

## **3. Unified Modeling Language (UML)**

### **What is UML?**

-   A **graphical language** used to describe the blueprint of software systems.
    
-   Helps in **visualizing, specifying, constructing, and documenting** software architecture.
    
-   Used by:
    
    -   **Software teams** – to design and communicate system structures.
        
    -   **Customers** – to understand functionality.
        
    -   **Stakeholders** – to ensure requirements are met.
        

### **Categories of UML Diagrams**

#### **1. Structural Diagrams (Depicting System Structure)**

-   **Class Diagram** – Defines object classes and their relationships.
    
-   **Component Diagram** – Represents high-level software components and dependencies.
    
-   **Object Diagram** – Depicts object instances and their relationships at runtime.
    

#### **2. Behavioral Diagrams (Depicting System Behavior Over Time)**

-   **Activity Diagram** – Illustrates workflows within the system.
    
-   **State Machine Diagram** – Shows states and transitions in the system.
    
-   **Use Case Diagram** – Represents interactions between users (actors) and the system.
    

#### **3. Interaction Diagrams (Depicting Communication Between System Elements)**

-   **Sequence Diagram** – Represents interactions over time.
    
-   **Communication Diagram** – Shows how components collaborate.
    

----------

## **4. Detailed Breakdown of Key UML Diagrams**

### **Use Case Diagrams**

-   Identify **actors** (users or external systems interacting with the software).
    
-   Define **use cases** (specific tasks within the system).
    
-   Important concepts:
    
    -   _Include_, _Extend_, _Generalization_ relationships.
        
-   **Symbols covered in class:** Use case notations, actor notations, and relationship arrows.
    

### **Class Diagrams**

-   Represent objects, their attributes, and relationships.
    
-   Includes:
    
    -   **Generalization/Inheritance (OOP principles)**
        
    -   **Associations** between objects.
        
-   **Symbols covered in class:** Class elements, association lines, and inheritance arrows.
    

### **Sequence Diagrams**

-   Represent **data flow** and **time-sequenced interactions** between objects.
    
-   Key elements:
    
    -   **Lifelines** (actors and system elements involved in interaction).
        
    -   **Messages** (data flow between components).
        
    -   **Execution occurrences** (denoting when an object is active).
        
    -   **Conditions and exception handling** (decision points in interactions).
        
    -   **Activation bars** (denoting active processes).
        
    -   **Repetitions and alternatives (alt notation for branching scenarios).**
        
    -   **Annotations and references for detailed notes.**
        
-   **Symbols covered in class:** Message arrows, activation bars, and interaction fragments.
    

----------

## **5. Behavioral Models**

-   Describe the dynamic aspects of the system, including:
    
    -   How it responds to external stimuli.
        
    -   The sequence of user and system interactions.
        
    -   The transition of system states over time.
        
-   Includes **Activity Diagrams**, **State Machine Diagrams**, and **Sequence Diagrams**.
    

----------

## **Conclusion**

Today's lecture emphasized the role of **system design and modeling** in software engineering. A well-defined design phase prevents common pitfalls and ensures a structured approach to development. Understanding UML diagrams is crucial for effective system representation and communication among stakeholders..

---
- A link for this week's material: [Lecture 4 material](https://moodle.bogazici.edu.tr/pluginfile.php/1792039/mod_resource/content/1/Software%20Design.pdf)
---
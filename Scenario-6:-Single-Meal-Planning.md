<img src="https://github.com/user-attachments/assets/5391efbe-83cd-415f-8d02-3acb76390e68" width="500" height="500" />

## **Scenario Title**  
- Budget-Based Single Meal Planning

## **User Profile**  
- Zeynep is a 34-year-old software engineer from Ankara who lives with her partner. With their busy work schedules, they struggle to maintain a balanced diet while keeping food expenses manageable. Zeynep wants to optimize their single meal to stay within their ₺350 single meal food budget while ensuring nutritional balance and variety.

## **Use Case**  
- Zeynep needs to create a single meal plan within her budget constraints and generate a consolidated shopping list.

## **Precondition**  
- Zeynep is registered and logged into the platform.  
- Zeynep has set dietary preferences (moderate protein, vegetarian-leaning) and allergen information (lactose intolerance) in her profile.
- She has provided allergen information (lactose intolerance).

## **Flow of Events**  
1. Zeynep navigates to the "Meal Planner" section from the main navigation menu.  
2. She selects "Create New Meal Plan" and chooses the "Single Meal Plan" option.  
3. Zeynep enters her budget for the meal (₺350) in the designated field.  
4. She selects her preferred meal type (breakfast, lunch, dinner).  
5. The system presents Zeynep with 5 meal options per category that fit within her budget allocations and based on dietary preferences, allergen warnings.  
6. For meal category, Zeynep reviews the options and selects recipes that match her preferences:  
   - Breakfast: Menemen, Oatmeal with Fruit, Whole Grain Toast with Avocado  
7. After finalizing her selections, Zeynep clicks "Generate Meal Plan" to complete the process.  
8. The system generates a shopping list for the meal.
9. If an ingredient is unavailable, the system suggests affordable alternatives.

## **System Response**  
- The system processes Zeynep's selections and generates a single meal plan.  
- The system calculates the total cost of all ingredients (₺342.50), showing she is under budget by ₺7.50.  
- A consolidated shopping list is created, combining all ingredients and eliminating duplicates.  
- The shopping list is organized by food categories (produce, dairy, grains, etc.) for easier shopping.  
- The system displays price comparisons across different markets, showing:  
   - A101: ₺342.50  
   - Migros: ₺364.75  
   - BIM: ₺337.80 (highlighted as the best option)  
- Zeynep receives a notification:  
  "Your single meal plan has been created successfully. Your shopping list is ready and will help you save approximately ₺12.20 compared to average prices."  
- The system saves the meal plan to Zeynep's profile for future reference.  

## **Requirements Covered**  
- **1.1.3.2.1.1: Standard User Permissions**  
  - **1.1.3.2.1.1.3** Users shall be able to create, edit, and delete personal meal plans.  
  - **1.1.3.2.1.1.5** Users shall be able to bookmark recipes and meal plans.  

- **1.2.1: Budget Grocery Search & Comparison**  
  - **1.2.1.2** The system shall allow users to compare grocery product prices among retailers.  
  - **1.2.1.5** The system shall display real-time pricing data for each product.  
  - **1.2.1.6** The system shall allow users to filter search results based on location, dietary restrictions, and budget limits.  
  - **1.2.1.3** The system shall update & display real-time stock availability.
  - **1.2.1.4** The system shall update & display real-time pricing data for each product.
  - **1.2.1.5** The system shall allow users to filter grocery results by budget & dietary needs.
  - **1.2.1.6** The system shall maintain a searchable directory of local food banks & farmers’ markets.

- **1.2.4: Meal Planning**  
  - **1.2.4.1** The system shall allow users to create daily meal plans.  
  - **1.2.4.2** The system shall offer meal plans according to user preferences and budget.  
  - **1.2.4.3:** The system shall provide a warning when the user's selections exceed the budget.
  - **1.2.4.4** The system shall offer an option to filter through possible meal plans.  
  - **1.2.4.5** The system shall generate consolidated shopping lists based on selected meal plans.  
  - **1.2.4.6** The system shall calculate and display the estimated total cost of the meal plan.  
  - **1.2.4.7** The system shall classify recipes according to meal categories.

- **2.3: Usability and Accessibility**  
  - **2.3.1** There shall be a simple help section to assist users in navigating the platform.  

## **Mockups**  
[To be implemented]
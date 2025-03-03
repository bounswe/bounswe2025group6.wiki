## **Scenario Title**  
- Budget-Based Weekly Meal Planning

## **User Profile**  
- Zeynep is a 34-year-old software engineer from Ankara who lives with her partner. With their busy work schedules, they struggle to maintain a balanced diet while keeping food expenses manageable. Zeynep wants to optimize their weekly meals to stay within their ₺350 weekly food budget while ensuring nutritional balance and variety.

## **Use Case**  
- Zeynep needs to create a personalized weekly meal plan within her budget constraints and generate a consolidated shopping list.

## **Precondition**  
- Zeynep is registered and logged into the platform.  
- Zeynep has set dietary preferences (moderate protein, vegetarian-leaning) and allergen information (lactose intolerance) in her profile.

## **Flow of Events**  
1. Zeynep navigates to the "Meal Planner" section from the main navigation menu.  
2. She selects "Create New Meal Plan" and chooses the "Weekly Plan" option.  
3. Zeynep enters her total budget for the week (₺350) in the designated field.  
4. She specifies her household size (2 adults) and selects her preferred meal distribution (breakfast, lunch, dinner).  
5. The system displays recommended meal allocation percentages (breakfast: 30%, lunch: 30%, dinner: 40%), which Zeynep accepts.  
6. Based on her inputs, the system calculates budget allocations:  
   - Breakfast: ₺105  
   - Lunch: ₺105  
   - Dinner: ₺140  
7. The system presents Zeynep with 5 meal options per category that fit within her budget allocations.  
8. For each meal category, Zeynep reviews the options and selects recipes that match her preferences:  
   - Breakfast: Menemen, Oatmeal with Fruit, Whole Grain Toast with Avocado  
   - Lunch: Lentil Soup, Chickpea Salad, Bulgur Pilaf with Vegetables  
   - Dinner: Vegetable Stew, Baked Fish with Potatoes, Pasta with Tomato Sauce  
9. As she selects each recipe, the system updates the remaining budget for each meal category.  
10. After finalizing her selections, Zeynep clicks "Generate Meal Plan" to complete the process.  

## **System Response**  
- The system processes Zeynep's selections and generates a comprehensive weekly meal plan.  
- The system calculates the total cost of all ingredients (₺342.50), showing she is under budget by ₺7.50.  
- A consolidated shopping list is created, combining all ingredients and eliminating duplicates.  
- The shopping list is organized by food categories (produce, dairy, grains, etc.) for easier shopping.  
- The system displays price comparisons across different markets, showing:  
   - A101: ₺342.50  
   - Migros: ₺364.75  
   - BIM: ₺337.80 (highlighted as the best option)  
- Zeynep receives a notification:  
  "Your weekly meal plan has been created successfully. Your shopping list is ready and will help you save approximately ₺12.20 compared to average prices."  
- The system saves the meal plan to Zeynep's profile for future reference.  

## **Requirements Covered**  
- **1.1.3.2.1.1: Standard User Permissions**  
  - **1.1.3.2.1.1.3** Users shall be able to create, edit, and delete personal meal plans.  
  - **1.1.3.2.1.1.5** Users shall be able to bookmark recipes and meal plans.  

- **1.2.1: Budget Grocery Search & Comparison**  
  - **1.2.1.2** The system shall allow users to compare grocery product prices among retailers.  
  - **1.2.1.5** The system shall display real-time pricing data for each product.  
  - **1.2.1.6** The system shall allow users to filter search results based on location, dietary restrictions, and budget limits.  

- **1.2.4: Meal Planning**  
  - **1.2.4.1** The system shall allow users to create daily meal plans.  
  - **1.2.4.2** The system shall offer meal plans according to user preferences and budget.  
  - **1.2.4.4** The system shall offer an option to filter through possible meal plans.  
  - **1.2.4.5** The system shall generate consolidated shopping lists based on selected meal plans.  
  - **1.2.4.6** The system shall calculate and display the estimated total cost of the meal plan.  

- **2.3: Usability and Accessibility**  
  - **2.3.1** There shall be a simple help section to assist users in navigating the platform.  

## **Mockups**  
[To be implemented]
## **Scenario Title**  
- Personalized Profile and Dietary Preference Configuration

## **User Profile**  
- Deniz is a 31-year-old fitness instructor from Eskişehir with multiple food allergies (nuts, shellfish) and dietary preferences (high-protein, low-carb). She has recently decided to take more control over her nutrition while adhering to a monthly food budget of ₺1500. Deniz wants to customize her profile to receive personalized recommendations that align with both her health needs and financial constraints.

## **Use Case**  
- Deniz needs to set up and manage her dietary preferences, allergen information, and budget parameters to receive tailored recipe and meal plan recommendations.

## **Precondition**  
- Deniz is registered and logged into the platform.
- Deniz has completed her basic profile information (name, email, location).

## **Flow of Events**  
1. Deniz navigates to the "My Profile" section from the user menu in the top-right corner.
2. She selects the "Preferences & Settings" tab to access her personalization options.
3. Under the "Dietary Preferences" section, Deniz:
   - Selects "High Protein" from the diet type dropdown
   - Sets "Low Carbohydrate" as a secondary dietary focus
   - Indicates she prefers to eat meat no more than 3 times per week
   - Sets her calorie target range (1800-2200 calories daily)
4. In the "Allergens & Restrictions" section, Deniz:
   - Checks boxes for "Tree Nuts" and "Shellfish" under allergies
   - Selects "Severe - Exclude all recipes with these ingredients" as her allergy severity
   - Adds "Avocado" to her "Disliked Foods" list
5. Under "Budget Settings," Deniz:
   - Enters her monthly food budget (₺1500)
   - Selects "Prioritize nutrition over cost" for algorithm balancing
   - Sets her household size (1 person)
   - Indicates she prefers to shop weekly
6. Deniz reviews the "Privacy" section and chooses to:
   - Make her recipes visible to other users
   - Keep her meal plans private
   - Allow anonymous usage of her dietary data for platform improvements
7. She clicks the "Save Preferences" button to update her profile.

## **System Response**  
- The system processes Deniz's preferences and displays a confirmation message: "Your profile preferences have been updated successfully!"
- A summary of her key settings appears:
  - **Dietary Focus**: High Protein, Low Carb
  - **Allergens**: Tree Nuts, Shellfish (Severe - Complete Exclusion)
  - **Budget**: ₺1500/month (approx. ₺375/week) for 1 person
- The system immediately updates her personalized recommendations:
  - Recipe suggestions now exclude all nut and shellfish ingredients
  - Meal plans are recalculated to prioritize protein while maintaining her budget
  - Shopping lists are optimized for weekly shopping frequency
- A notification appears: "Based on your new preferences, we found 28 high-protein recipes under ₺30 per serving that match your dietary needs."
- The dashboard shows personalized statistics:
  - **Budget Utilization**: Recommended weekly grocery spend of ₺350-₺375
  - **Nutrition Balance**: Protein 30%, Carbs 30%, Fat 40% recommended distribution
  - **Allergen Safety**: Automatic filtering active for 2 allergens
- The system suggests Deniz complete a "Flavor Profile Quiz" to further refine her recommendations.
- A prompt appears asking if Deniz would like to generate a starter meal plan based on her new preferences.

## **Requirements Covered**  
- **1.1.2: Profile Management**
  - **1.1.2.1.2** Users shall be able to view and edit their profile information.
  - **1.1.2.1.3** Users shall be able to set dietary preferences for personalized recommendations.
  - **1.1.2.1.7** Users shall be able to manage their notification preferences.
  - **1.1.2.1.8** Users shall have the option to set their profile visibility to public or private.

- **1.1.3.2.1.1: Standard User Permissions**
  - **1.1.3.2.1.1.3** Users shall be able to create, edit, and delete personal meal plans.
  - **1.1.3.2.1.1.7** Users shall be able to access nutrition tips based on dietary preferences.

- **1.2.1: Budget Grocery Search & Comparison**
  - **1.2.1.6** The system shall allow users to filter search results based on location, dietary restrictions, special preferences, and budget limits.

- **1.2.4: Meal Planning**
  - **1.2.4.2** The system shall offer meal plans according to the user preferences and budget.

- **2.2: Security and Privacy**
  - **2.2.4** The system shall comply with applicable data protection regulations.

## **Mockups**  
[To be implemented]
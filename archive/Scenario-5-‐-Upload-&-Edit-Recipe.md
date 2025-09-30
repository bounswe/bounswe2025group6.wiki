<img src="https://github.com/user-attachments/assets/bd0fd014-9d08-46ac-89f0-a12255a6c3dd" width="500" height="500" />

## **Scenario Title**  
- Recipe Upload and Editing

## **User Profile**  
- Hilal is a 21 year old electrical engineer who enjoys cooking in her free time. She loves experimenting with recipes and sharing her creations online. Today, she wants to upload her recipe for Mücver (Turkish zucchini fritters) to the platform. After publishing, Hilal sees a comment from one of her friends mentioning that the recipe could use a bit more salt. She decides to edit and update the recipe based on the feedback.

## **Use Case**  
- Hilal needs to upload her Mücver recipe and then edit it to adjust the salt quantity to ensure it tastes just right for others.

## **Precondition**  
- Hilal is a registered user and is logged into the platform.  
- Hilal knows the Mücver recipe, including all ingredients and instructions.
- Hilal has a device that can take a picture of the recipe.

## **Flow of Events**  
1. Hilal logs into the platform and navigates to the "Upload Recipe" section.  
2. She enters the title of the recipe "Mücver" and adds a detailed description of the ingredients and instructions.  
3. Hilal uploads a photo of the finished dish to accompany the recipe.  
4. She lists all the ingredients, including zucchini, eggs, flour, herbs, and a small amount of salt.  
5. Hilal publishes the recipe.  
6. After reviewing her recipe, Hilal notices that she used too little salt.  
7. She navigates to her uploaded recipe and clicks on the "Edit" button.  
8. Hilal updates the ingredient list, adjusting the salt amount to her preferred level.  
9. She saves the changes and confirms that the recipe has been updated.

## **System Response**  
- **Successful Upload**: The system displays a confirmation message like “Recipe successfully uploaded! Your Mücver recipe is now available to others Hilal”.  
- **Successful Edit**: The system displays a confirmation message like “Your recipe has been updated successfully”.  
- **Failed Upload/Edit**: If there are any issues (e.g., missing ingredients or upload errors), the system displays an error message prompting Hilal to fix the issue (e.g., “Please provide a valid image” or “All ingredient fields must be filled”).

## **Requirements Covered**

- **1.1.3: User Types and Permissions**  
  - **1.1.3.2.1.4** Users shall be able to upload, edit, and delete personal recipes with cost breakdowns.  
  - **1.1.3.2.1.6** Users shall be able to comment on and rate recipes.

- **1.2.3: Community Recipe Sharing**  
  - **1.2.3.1** The system shall allow users to upload recipes.  
  - **1.2.3.2** The system shall allow users to share recipes.  
  - **1.2.3.3** The system shall provide step-by-step guides for meal preparation for each recipe.  
  - **1.2.3.4** The system shall display detailed cost breakdowns per serving for each recipe.  
  - **1.2.3.5** The system shall display detailed ingredient lists for each meal recipe, including quantities (e.g., grams, liters), allergen information, and market-specific prices.  
  - **1.2.3.6** The system shall allow users to edit their uploaded recipes after publication.  
  - **1.2.3.7** The system shall notify users when their recipe has been successfully uploaded or edited.

- **1.2.5: Image Handling and Media Uploads**  
  - **1.2.5.1** The system shall allow users to upload images for their recipes.  
  - **1.2.5.2** The system shall ensure that images are correctly displayed with recipe details.

- **2.2: Security and Privacy**  
  - **2.2.1** Passwords shall be stored securely using hashing. (Security for user accounts to ensure recipe uploads are protected.)  

## **Mockups** 
### Upload a Recipe
![Upload Recipe](https://github.com/user-attachments/assets/7fb71776-6763-4293-bf10-1b5190a6ab10)
### Edit a Recipe
![Edit Recipe](https://github.com/user-attachments/assets/b3cba1bf-0c5e-43dd-9e18-745afa4f05f8)

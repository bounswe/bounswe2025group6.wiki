## Elicitation Questions and Answers:

### 1. Meal Planner Functionality
1. Have we appropriately defined the functionality and underlying logic of the meal planner, and ensured that the other pages are designed consistently? 
    - Yes, the project outline and the meal planner concept explained to the customer were clear. In the meal planner, a budget is entered, and based on this budget, it suggests recipes. The prices of the ingredients in these recipes are also retrieved in a budget-friendly manner.
 
2. Should the meal planner be designed solely for daily or single-meal planning?  
    - The budget should be provided for a single meal.
3. If the meal planner is intended to operate on a daily basis, should users provide separate budget allocations for breakfast, lunch, and dinner, or should the system allocate funds based on a predetermined ratio?  
    - Since the meal planner will work for a single meal, this question is not relevant.
    - A predefined budget can be used for daily planning as an additional option.
4. How does the budget meal planner work? For example, should we offer price range options on the search bar (e.g., 100–200 TL, 200–500 TL), and should the search return recipes that satisfy this budget constraint along with their corresponding shopping list and cost?  
    - The system will generate meals based on the given budget and provide information on where the ingredients can be purchased.
    - Each product will have multiple price options.
    - Should there be a price comparison feature?
    - **????** This part needs further clarification. 
5. Should recommendations be based solely on budget, or should nutritional aspects also be considered?
    - Should we allow users to set a minimum protein intake (e.g., +30g protein)?
    - Dietitians can rate recipes, and if a user prefers healthy meals, we can set a "health coefficient" alongside a price coefficient to determine recommendations.
    - Instead of a fixed +30g protein rule, a general health score could be used, selecting the most affordable option within that score range.

### 2. Data Import and Pricing Functionality
6. Should we implement a feature to import data from the web for large grocery markets (for example, by scraping data from A101, Bim, and Migros) while allowing local markets to register and input their own information? Is this approach acceptable?  
    - Scraping seems necessary, at least for one major retailer.

7. I am uncertain about how to obtain current pricing; is this functionality necessary? Should prices be updated on a regular basis (if so, at what interval), or should we capture pricing data once and use those static prices (assuming we obtain market data via scraping)?  
    - Prices fluctuate (e.g., an item costing 50 TL today may be 100 TL next month).
    - If we have a reliable scraping mechanism, frequent updates wouldn't be an issue.
    - If scraping is not implemented, market users should be required to update prices weekly; otherwise, outdated prices should be considered invalid and not displayed.

8. For instance, if one liter of milk costs 20 Turkish Lira and a recipe requires 0.5 liters—but milk is not sold in 0.5-liter quantities—should the system calculate the cost proportionally as if 0.5 liters were purchased, thereby ensuring accurate monthly accounting?
    - Should half a liter of milk be considered as 10 TL (half of a 20 TL milk package) or 20 TL (since you must buy the full package)?
    - The correct approach is to proportionally distribute the cost, meaning 0.5 liters would be considered 10 TL.

### 3. Recipe and Ingredient Management
9. Should recipes and ingredients include fields for nutritional information (e.g., fat, protein, etc.) in addition to calories?  
    - Including fat and protein values would be beneficial. If left to our decision, it would be a good addition.

10. Should the system provide functionality to suggest which recipes can be prepared given a set of available ingredients?  
    - Should users be able to enter what they have at home (e.g., "I have milk and eggs") and get recipe suggestions?
    - If we have an expert-driven approach, this could be implemented, but it may be complex.
    - A simpler filtering system could also work instead of full automation.
    - Not essential, but could be a useful feature.

11. When a recipe is provided, should the system automatically generate a shopping list?
    - Yes, this is a necessary feature.

### 4. User Roles, Registration, and Profile Information
12. We have constructed the following user structure:
  - User roles:** Non-registered user, registered user, admin.
  - User types:** Experienced cook, home cook, dietitian, or casual user (all falling under the user entity).
  - Market types:** Local market account (BUKOOP), farmer’s market account, supermarket account (e.g., A101, Bim) – all considered market entities.  
    Is this user structure acceptable?  
    - It seems suitable.
    - Dietitians should upload a verification document for validation. Pretend it as validated
    - Market admins are also should be pretended as valid
13. How detailed should the registration process be? For example, should a market owner be required to provide an identification number?  
    - Pretend it as someone verified them
14. Should we include a password reset system that utilizes email verification?  
    - It would be a good feautre
15. Which information and features should a dietitian’s personal page include (e.g., name, university/college where they obtained their degree(s), areas of expertise, phone number, email, clinic location, website link)?
    - Well suitable
16. Should there be a reviewer role (for example, dietitians reviewing home cooks)?
    - Users can publish recipes, and dietitians can rate recipes separately to highlight verified healthy meals.
    - Regular users can like recipes, but only dietitians can rate them (health category). 
    - Note:In the last questions we decided on that: Everybody can rate each other in terms of e.g budget friendly, flavor.. However, only dietitians can rate them in terms of health.
    - We can differentiate dietitian-rated recipes from regular ones by separating them into different feeds or filtering them.

### 5. User Interaction and Social Features
17. Should users have the ability to follow other users? Are we envisioning a Twitter-like application or a static cookbook-style application?  
    - Users should be able to follow each other, creating personalized feeds based on followed users.

18. Should users be allowed to view each other’s meal plans? (Note: Our meal plan functionality retrieves recipes based on budget constraints and is considered public.)  
    - Should friends be able to see each other's meal planners?
    - Visibility settings for posts could be implemented (e.g., only me, only followed users).
    - Not strictly necessary but would be a nice feature.
19. Should users be allowed to edit or delete their own comments, or should only an admin have the capability to delete them?  
    - Deleting comments is better than allowing edits.
    - What level of permissions should admins have?

20. On the Q&A page, should responses be limited to dietitians only, or should all users be able to answer?
    - Only dietitians should be able to answer.
    - Other users can interact in a separate community forum instead.

### 6. Market and Community Features
21. Is a food bank feature necessary? Given potential communication challenges, would a demonstration market be sufficient?  
    - A101 and Bim count as local food markets in this context.
    - Farmers' markets could be integrated using data from e.g [IBB HAL FİYATLARI](https://tarim.ibb.istanbul/avrupa-yakasi-hal-mudurlugu/hal-fiyatlari.html)
    - For others, we can upload the data manually, if we can we would scrap

22. Should there be a dedicated market page displaying details such as address, telephone number, and operating hours, or should it only present a general list of items?  
    - No need such details.
23. Should there be a section for recorded recipes where users can view recipes they have submitted previously?
    - Bookmarking would be useful.
    - Should we store meal plan history (e.g., "I used this meal plan two days ago")?
    ->  Not essential but would be a nice feature.

### 7. Additional Functionalities and Considerations
24. Do recipes include meal tags (such as breakfast, lunch, dinner, or snacks), and if so, should these be limited to a few categories or be more comprehensive?
    - This is up to us.
25. Should we include a warning tag for allergens on recipes or ingredients?  
    - Kinda, it would be good but not necessary
26. How should we define a “budget-friendly” grocery? Should it be an automatically added tag based on predefined constraints, or should it be influenced by user ratings?  
    - Simply displaying the cheapest available version of each ingredient is sufficient.
27. Regarding user budget constraints, should the system store a parameter in the user’s account so that searches for recipes only display those within the specified budget, or should the user specify a budget (or an interval) each time they search for recipes or meal plans?  
    - Not necessarily but, users can set a default budget for meal plans, and the system will remember it for future searches.
28. Should there be a history page where users can view their previous meal plans?
    - Q23

### 8. Administrative and Scale Features
29. What level of administrative privileges should be granted to the admin?  
    - Admins should be able to delete users, remove posts, and handle user reports.
    - Posts should have a reporting option for users.
    - It is suitable to think admin as the person that reviews and accepts verification documents of dietitians and market managers. Pretend them as DONE!
30. Should there be a scale feature, and if so, which categories should it cover (e.g., nutrition, budget, taste, difficulty)?
    - Dietitians should handle health ratings, while users can rate recipes separately.
    - Health rating should only be given by dietitians.

### Additional Questions:
1. How often should we update the prices? Or do we even do that? Can we simply scrape data for one time and keep going with this data? (This questions assumes a101 and so on don't create their accounts and put their prices themselves)
    + A market manager user type will be created for A101 and Bim, and we will assume that these markets have a dedicated user for managing prices.
    + Prices will be entered initially, and we will update them weekly to ensure accuracy.(First approach)
    + An alternative approach is to increment prices based on TÜİK inflation rates, which might be a more practical solution.

2. Should we implement the nearest market to me? (I hope we don't)
    + Not a mandatory feature.
3. Should we retrieve the sales data? (Apple is %30 percent of for one week (BIM)) If not, please note that it may be challenging to obtain this information from alternative sources. We hope markets should log their information about their sales.
    + It seems unlikely that we will include discounts and promotions in our system.
3. How should we handle scraping for price data?
    - A fixed list of essential grocery items will be used as the basis for scraping price data.


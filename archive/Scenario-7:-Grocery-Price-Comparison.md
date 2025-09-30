<img src="https://github.com/user-attachments/assets/f629668b-7b91-4139-baf7-4cb242737ff9" width="500" height="500" />

## **Scenario Title**  
- Market Price Comparison and Shopping Optimization

## **User Profile**  
- Mert is a 28-year-old graduate student living on a tight monthly stipend in İzmir. As a budget-conscious shopper, he meticulously tracks his spending and wants to maximize his purchasing power by finding the best deals on groceries. Mert typically shops once a week and allocates ₺200 for groceries, which he needs to stretch as far as possible.

## **Use Case**  
- Mert needs to compare prices across different markets to find the best deals for his shopping list items.

## **Precondition**  
- Mert is registered and logged into the platform.
- Mert has a predetermined shopping list either created manually or generated from a meal plan.

## **Flow of Events**  
1. Mert navigates to the "Grocery Comparison" section from the main navigation menu.
2. He views his current shopping list which includes: pasta (500g), tomato paste (400g), olive oil (500ml), eggs (10-pack), chicken breast (1kg), and various vegetables.
3. Mert clicks the "Compare Prices" button to initiate a market comparison.
4. The system displays his shopping list items with prices across multiple markets (A101, BIM, Migros, and local stores).
5. Mert notices that pasta is cheapest at BIM (₺12.50), while eggs are significantly cheaper at A101 (₺28.90 vs. ₺32.50 elsewhere).
6. He uses the "Sort by Total Price" feature to see which market offers the lowest overall price for his entire shopping list.
7. Mert also checks the "Price History" graph for olive oil, noticing a recent price drop at Migros.
8. He toggles the "Include Special Offers" option to see if any items on his list are currently discounted.
9. Mert discovers that chicken breast is on a 20% discount at A101 this week.
10. He uses the "Optimize Shopping" feature, which suggests the most cost-effective way to purchase all items across different markets.

## **System Response**  
- The system processes Mert's shopping list and displays a comprehensive price comparison table across markets.
- Each item shows individual prices at each market, with the lowest price highlighted in green.
- The system calculates total costs if all items were purchased at a single market:
  - A101: ₺186.75
  - BIM: ₺190.20
  - Migros: ₺204.50
  - Local Market: ₺197.80
- The "Optimize Shopping" feature recommends splitting purchases:
  - A101: Eggs, chicken breast, carrots (Total: ₺68.40)
  - BIM: Pasta, tomato paste, onions (Total: ₺32.75)
  - Local Market: Fresh vegetables, olive oil (Total: ₺76.50)
  - Combined Optimized Total: ₺177.65 (Savings of ₺9.10 compared to shopping only at A101)
- The system displays a notification: "Shopping at multiple markets as recommended will save you approximately ₺9.10. Would you like to save this optimized shopping plan?"
- Mert receives price alerts for items that have recently decreased in price or are on special promotion.
- The system offers an option to export the optimized shopping list to the mobile app for in-store use.

## **Requirements Covered**  
- **1.2.1: Budget Grocery Search & Comparison**  
  - **1.2.1.1** The system shall allow users to search for grocery products across multiple retailers by category, name, or price.
  - **1.2.1.2** The system shall allow users to compare the prices of grocery products among retailers.
  - **1.2.1.4** The system shall display real-time stock availability for each product.
  - **1.2.1.5** The system shall display real-time pricing data for each product.
  - **1.2.1.6** The system shall allow users to filter search results based on location, dietary restrictions, special preferences, and budget limits.

- **1.1.3.2.1.1: Standard User Permissions**  
  - **1.1.3.2.1.1.5** Users shall be able to bookmark recipes and meal plans.
  - **1.1.3.2.1.1.7** Users shall be able to access nutrition tips based on dietary preferences.

- **2.3: Usability and Accessibility**  
  - **2.3.1** There shall be a simple help section to assist users in navigating the platform.
  - **2.3.2** There shall be a FAQ page.

## **Mockups**  
[To be implemented]
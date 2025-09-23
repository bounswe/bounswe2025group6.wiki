<img src="https://github.com/user-attachments/assets/b909c038-fb1d-45de-93e9-514aef076388" width="500" height="500" />

## **Scenario Title**  
- Market Product Updates and Inventory Management

## **User Profile**  
- Osman is a 45-year-old owner of "Yeşil Köşe," a small neighborhood grocery store in Kadıköy, Istanbul. His shop specializes in organic produce and local goods. As a small business owner competing with large chain stores, Osman wants to attract budget-conscious customers by showcasing his competitive prices and unique local products. He needs to regularly update his inventory and pricing to stay relevant.

## **Use Case**  
- Osman needs to update his store's product inventory, prices, and special offers on the platform to attract more customers.

## **Precondition**  
- Osman is registered and verified as a Market User on the platform.
- Osman has previously uploaded his basic store information (location, hours, contact details).
- He has an existing product catalog on the platform.

## **Flow of Events**  
1. Osman logs into his Market User dashboard and navigates to the "Inventory Management" section.
2. He clicks on "Bulk Update Prices" to adjust prices for multiple products that have changed.
3. Osman uploads a spreadsheet with his updated pricing for 25 products, including fresh seasonal vegetables.
4. The system processes the upload and highlights potential errors or inconsistencies.
5. Osman manually corrects two pricing errors flagged by the system.
6. He then navigates to "Add New Products" to include recently sourced items.
7. Osman adds details for "Local Organic Honey" including:
   - Product name
   - Category (Honey & Sweeteners)
   - Price (₺120 for 750g)
   - Organic certification information
   - Source (local producer name)
   - Stock quantity (15 jars)
   - Product image
8. He navigates to "Special Offers" and creates a weekend promotion: "20% off all fresh vegetables from Friday to Sunday."
9. Osman marks several items as "Local Specialty" to highlight unique products not available in chain stores.
10. He reviews his store's competitive pricing analysis provided by the system, which shows his prices compared to nearby supermarkets.

## **System Response**  
- The system processes Osman's bulk price update and displays a confirmation: "25 product prices updated successfully. 2 potential errors were identified and corrected."
- When Osman adds the new honey product, the system:
  - Assigns it a unique product ID
  - Adds it to relevant search categories (Honey, Organic Products, Local Specialties)
  - Makes it visible to users searching for honey products
  - Highlights it as "Newly Added" for regular customers of his store
- The system processes the weekend promotion and creates an automatic alert:
  - Users who have saved Yeşil Köşe as a preferred store receive a notification
  - The promotion appears in "Special Offers" searches
  - Vegetable products show the discount in price comparisons during the promotional period
- The system updates Osman's store profile with current statistics:
  - Total products: 326
  - Updated in last 24 hours: 25
  - Current promotions: 1
  - Competitive price index: 92% (meaning prices are 8% lower than market average)
- The system generates a weekly report showing:
  - Most viewed products in his store
  - Price comparison with nearby markets
  - Suggested price adjustments for better competitiveness
  - User engagement statistics (saves, views, inclusion in shopping lists)

## **Requirements Covered**  
- **1.1.3.2.1.4: Market User Permissions**
  - **1.1.3.2.1.4.1** Market users shall have all general registered user permissions.
  - **1.1.3.2.1.4.2** Market users shall be able to list available products or ingredients.
  - **1.1.3.2.1.4.3** Market users shall be able to manage inventory and pricing.

- **1.2.1: Budget Grocery Search & Comparison**
  - **1.2.1.3** The system shall update real-time stock availability for each product.
  - **1.2.1.4** The system shall display real-time stock availability for each product.
  - **1.2.1.5** The system shall display real-time pricing data for each product.

- **1.2.3: Community Recipe Sharing**
  - **1.2.3.5** The system shall display detailed ingredient lists for each meal recipe, including quantities, allergen information, and market-specific prices.

- **2.3: Usability and Accessibility**
  - **2.3.1** There shall be a simple help section to assist users in navigating the platform.

## **Mockups**  
[To be implemented]
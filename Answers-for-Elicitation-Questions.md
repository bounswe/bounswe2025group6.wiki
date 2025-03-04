## Elicitation Questions:

### 1. Meal Planner Functionality
1. Have we appropriately defined the functionality and underlying logic of the meal planner, and ensured that the other pages are designed consistently? 
- 
 
2. Should the meal planner be designed solely for daily or single-meal planning?  
- Bütçeyi verelim tek öğüun
3. If the meal planner is intended to operate on a daily basis, should users provide separate budget allocations for breakfast, lunch, and dinner, or should the system allocate funds based on a predetermined ratio?  
- tek yemek olduğu için elendi
- predefined bütçe üzerinden günlük /bu ayrı bir opsiyon olmuş olur
4. How does the budget meal planner work? For example, should we offer price range options on the search bar (e.g., 100–200 TL, 200–500 TL), and should the search return recipes that satisfy this budget constraint along with their corresponding shopping list and cost?  
- Meal çıkarıyorsun fiyata göre bunların alabileceği yerleri veriyoruz
- Her ürün için birden fazla fiyat
- Karşılaştırma olacak mı? 
- Tam anlamadım burayı
5. Should recommendations be based solely on budget, or should nutritional aspects also be considered?
- protein +30 seçtirmeli miyim? Diyetisyenler puanlayabilir, sağlıklı bir şey istiyorsa ucuz coeeficientı ve sağlıklı coeff biz karar veririz. Sağlık puanı + 4 e bakarız mesela ondan da en ucuzunu seçebiliriz. yani +30 protein çok make sense değil

### 2. Data Import and Pricing Functionality
6. Should we implement a feature to import data from the web for large grocery markets (for example, by scraping data from A101, Bim, and Migros) while allowing local markets to register and input their own information? Is this approach acceptable?  
- Scrap lazım gibi en azından biri için

7. I am uncertain about how to obtain current pricing; is this functionality necessary? Should prices be updated on a regular basis (if so, at what interval), or should we capture pricing data once and use those static prices (assuming we obtain market data via scraping)?  
- Bugün 50 lira bi ay sonra 100 lira. Scraping mekanizmamız düzgünse zor değil ama Scrapigin olmadığı durumda market kullanıcıları her hafta fiyatları updatelemesini şart koşmalıyız, updatelenmemişler yokmuş gibi davranılabilr.


8. For instance, if one liter of milk costs 20 Turkish Lira and a recipe requires 0.5 liters—but milk is not sold in 0.5-liter quantities—should the system calculate the cost proportionally as if 0.5 liters were purchased, thereby ensuring accurate monthly accounting?
- yarım süt 10 lira mı 20 (1 paket) lira mı?
+ 10 lira

### 3. Recipe and Ingredient Management
9. Should recipes and ingredients include fields for nutritional information (e.g., fat, protein, etc.) in addition to calories?  
- Yağ protein olmalı mı? bize kalmış olursa iyi olabilir

10. Should the system provide functionality to suggest which recipes can be prepared given a set of available ingredients?  
- Dolabımda süt var o var bu var bana recipe ver diyecek miyiz?
+ Uzmanı varsa yapalım ama sıkıntı gibi. Direkt düz filtreleme de olabilir.
+ yapsanız olur necessity değil


11. When a recipe is provided, should the system automatically generate a shopping list?
- Bu zaruri geçtik bunu 

### 4. User Roles, Registration, and Profile Information
12. We have constructed the following user structure:
    - **User roles:** Non-registered user, registered user, admin.
    - **User types:** Experienced cook, home cook, dietitian, or casual user (all falling under the user entity).
    - **Market types:** Local market account (BUKOOP), farmer’s market account, supermarket account (e.g., A101, Bim) – all considered market entities.  
    Is this user structure acceptable?  
- bUnlar mantıklı mı update lazım mı? experienced cook Dieti
+ Dieticians için validation için belge yükler manuel devam eder
+ Market adminleri de valide edilmiş gibi hayatımıza devam edecez
13. How detailed should the registration process be? For example, should a market owner be required to provide an identification number?  
+ Validation pretended şekli

14. Should we include a password reset system that utilizes email verification?  
+ Olması iyi olur
15. Which information and features should a dietitian’s personal page include (e.g., name, university/college where they obtained their degree(s), areas of expertise, phone number, email, clinic location, website link)?
+ Gayet makul   
16. Should there be a reviewer role (for example, dietitians reviewing home cooks)?
+ User da yayınlayabilir. Recipe puanlayabilirler. Diyetisyenlerin "verified" diye daha öne çıkarılabilir beğendikleri tarifler
+ like ve rating farklı olmalı user-user : like user-diyetisyen: rate
+ Diyetisyen kontrolünde experienced oldu
+ Filrteleme veya farklı feedlerde bunları gösterme şeklinde onları userdan ayırabiliriz

### 5. User Interaction and Social Features
17. Should users have the ability to follow other users? Are we envisioning a Twitter-like application or a static cookbook-style application?  
+ Kullanıcılar birbirlerini takip eder, sana özel- takip edilenler

18. Should users be allowed to view each other’s meal plans? (Note: Our meal plan functionality retrieves recipes based on budget constraints and is considered public.)  
+ Arkadaşımın meal planerını görebilir miyim? Postlarda veya planlerde visibility ayarları yapılabilir, only me , only followed. Necessary değil gibi ama iyi olur.
19. Should users be allowed to edit or delete their own comments, or should only an admin have the capability to delete them?  
+ Editleme yerine silme daha iyi olur! 
+ Adminin yetkinlikleri?  

20. On the Q&A page, should responses be limited to dietitians only, or should all users be able to answer?
+ SAdece dietitians cevap versin
+ diğerleri zaten community forumu kullanabilir

### 6. Market and Community Features
21. Is a food bank feature necessary? Given potential communication challenges, would a demonstration market be sufficient?  
- local food = a101 bim miş
- Farmers market için ibb hal fiyatları ordan scrab
- Diğerleri için manuel girilebilir, scrapleyebilirsek scrapleyebiliriz.

22. Should there be a dedicated market page displaying details such as address, telephone number, and operating hours, or should it only present a general list of items?  
- geç bunları geç geç
23. Should there be a section for recorded recipes where users can view recipes they have submitted previously?
- bookmark iyi olur
- history sayfası: 2 gün önce bu meal plannerı aldım historysini tutmalı mıyım?  çok da gerekli değil olsa da olur

### 7. Additional Functionalities and Considerations
24. Do recipes include meal tags (such as breakfast, lunch, dinner, or snacks), and if so, should these be limited to a few categories or be more comprehensive?
- Bize kalmış
  
25. Should we include a warning tag for allergens on recipes or ingredients?  
- Alerjen listesi? olsa iyi olur
26. How should we define a “budget-friendly” grocery? Should it be an automatically added tag based on predefined constraints, or should it be influenced by user ratings?  
- basitçe en ucuz versiyonlarını göstermesi ok ya!
27. Regarding user budget constraints, should the system store a parameter in the user’s account so that searches for recipes only display those within the specified budget, or should the user specify a budget (or an interval) each time they search for recipes or meal plans?  
- Abi ben hep 50 liralık alıyorum olur mu?  + spesifik bir meal request edilebilir, girdiği şey orada kalır. Plannerı açtığında önceden otomatik girdiği rakam gelir. Profilde böyle bir bilginin gerekliliği önemi yok profilde. Önceki ye
28. Should there be a history page where users can view their previous meal plans?

### 8. Administrative and Scale Features
29. What level of administrative privileges should be granted to the admin?  
+ kullanıcı delete etme, forumdan post kaldırma, şikayetler ona gider. Postlara report opsiyonu olmalı! Admin her şeyi manuel olarak kontrol eden biri gibi pretend edicez.
30. Should there be a scale feature, and if so, which categories should it cover (e.g., nutrition, budget, taste, difficulty)?
+ yıldızlarda neler olmalı? ratingi sadece diyetisyen alsın dedik. Kullanıcıların rating verebiir. Healthynin ratingi diyetisyenlerde

### Additional Questions:
1. How often should we update the prices? Or do we even do that? Can we simply scrape data for one time and keep going with this data? (This questions assumes a101 and so on don't create their accounts and put their prices themselves)
+ a101 için bim için manager diye bir kullanıcı oluşturacaz. Öyle bir kullanıcı olduğunu varsayabiliriz. 
+ İlk seferinde fiyatları gireriz, her hafta o fiyatları yenileriz?
+ Tüik enflasyonu ile increment edebilriiz (Daha güzel olur)

2. Should we implement the nearest market to me? (I hope we don't)
+ Konum bazlı ? girmek zorunda değiliz
3. Should we retrieve the sales data? (Apple is %30 percent of for one week (BIM)) If not, please note that it may be challenging to obtain this information from alternative sources. We hope markets should log their information about their sales.
+ indirim yok gibi ya

+ Scraping için sabit malzemelrimiz var


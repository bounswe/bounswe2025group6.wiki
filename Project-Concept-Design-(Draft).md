## Suzan Hoca Definitions:
- A platform educating users on affordable food options, meal prep, and nutrition:
   - Find and compare budget-friendly grocery options R1 
   - Learn simple, nutritious meal prep techniques R2
   - Connect with local food banks and farmers' markets R3
- Key Features:
   - Budget meal planner with shopping lists R4 (sorular sorulması lazım) (tek yemekse receipe hub, öbür türlü yeni bir sayfa meal plan)
   - Community recipe-sharing with cost breakdowns R5 (reciepe hub)
   - Nutrition tips from dietitians and experienced home cooks R6 (comm forum)

# Think about these:
- Kişi sayısı muhabbetleri bir düşünülmeli ne nasıl tutulacak sorgular nasıl atılacak tek kişi bazlı mı vs
- We should define experirnced home cook
- Follow and rate other people is a bad requirment divide each action (one for follow, one for rate, describe these events)
- For them i become follower (is a requirment)
- User have a following list (is a requirement)

# Ideas:
 - yemeklerin sağlık diyetisyenler veriyo 5lik scale, kullanıcı tat, zorluk 5 lik sclae
 - birim fiyatı mı tutmalıyız, ürünler için süt
 - üye olurken doğru bilgi vermesi için adımlar olacak mı ticaret sicil numarası falan
 - Leaderboard haftanın en çok yorum yıldız alan tarifi 
 - meal plan oluştururken sadece fiyata göre opsiyonlar sunup onlardan mı seçtirmeliyim. Yoksa proteini karbonhidratı yağına göre de seçim yapmalı mı? Yine aynı opsionlar geldi ama sorted proteine göre geldi en yukarda falan.
 - alerjiyi kullanıcının bir fielda olarak alalım ona hiç o recipeleri göstermeyelim
 
# Requirments:
 - registered accountların içinde kaç yıldır yemek yaptığım infosu gömülecek R6'da lazım
 - receipler yorum atılabilecek. 
 - yemek zorluk seviyesi 5lik scale
 - yemeklerin kahvaltı, öğlen yemeği, akşam yemeği infosu
 - yemeklerin kalori, protein, karbonhidrat, yağ miktarları
 - yemeklerin fiyatları
 - yemeklerin içindeki malzemelerin fiyatları
 - yemek kaç kişilik
 - yemeklerin içindeki malzemelerin alerjenleri?
 - receipes can be filtered and sorted by like count, difficulty, price, calorie 
 - receipes, forum posts, Q/A posts can be searched by name and user 
 - trending receipes most liked
 - yemek = receipe
 - marketlerin çalışma saatleri
 - receipte olan hiçbir markette bulamadığım şeyleri kullanıcıya receip ekranında göstermem lazım

## Meal plan şöyle çalacak:
- kullanıcı 100 lira girdi. Kafamdan bir oran gömdüm backende (3 - 3 - 4, kahvaltı - öğlen - akşam). 30 Lira kahvaltıya denk geldim. 30 lira öğlen yemeğine. 40 lira akşam yemeğine.
- Gittim 30 liralık her kahvaltıyı, 30 liralık her öğlen yemeğini, 40 liralık her akşam yemeğinin hepsini gömdüm. 
- Kullanıcı bu 5 tane karşısına çıkan kahvaltıdan birini seçti, 5 tane öğlen yemeğinden birini seçti, 5 tane akşam yemeğinden birini seçti.
- Kullanıcının o yemekler için ne lazım olacağının hepsini hem yemek için ayrı ayrı hem de total olarak kaydettim. 
- Sonra bunların fiyatları en ucuz market için verdim.  Kahvaltı a101, öğlen migros, ve hepsini total olarak da verdim 
- gidip diyorum ki totalde mesela hepsi a101 için 110 lira bunu göstermiyorum. Eğer migros sağlıyorsa migrosu gösteriyorum.
- Eğer hiçbir market 100 liradan daha ucuza sağlayamıyorsa, o zaman böyle bir market yok, hepsini ayrı ayrı al diyorum.

## Receipe Hub şöyle çalışacak:
- Yukarda sort, filterlar var. Yemek kalorisi, fiyatı, like sayısı falan.
- Scrollanıyo tabii ki
- Herkes kendi yaptığı yemekleri paylaşabiliyor. 
- Yemekler comment, like falan alabiliyo
- İçeriklerini girmesi zorunlu, fiyatları biz halledice her market için kaç lira olduğu postun sağ altında falna gösterilecek
- Kaç like aldığı comment aldığı gösterilcek. Twitterdaki gibi commentlere tıklayıp okuyabilecek
- Yemeği yapan kullanıcı ismi varsa pp si kaç yıllık aşçı olduğu sol üstte falan gösterilsin
- Varsa receipt fotosu
- Fiyat hesaplar gibi kalori, yağ, protein, karbonhidrat 
- ürünlerin kaç gram olduğu falan kesinlikle lazım bunun için

## Grocerry Comparison şöyle çalışacak:
https://marketfiyati.org.tr/kategori/K%C4%B1rm%C4%B1z%C4%B1%20Et
- Kategorilere göre ürünlerin listelendiği bir sayfa bu. 
- Filtre olarak migros a101 falan seçebiliyorum (marketi)
- Ürün miktarı (1L, 2L, 1000g falan)
- Ürüne tıkladığımda ürünün sayfası var. Hangi markette kaç lira bu yazıyo
- Null değilse ürünün ratingi var 5lik scalede. Yıldızlı falan belki
- Varsa ürün fotoğrafı

## Profile pages şöyle çalışacak:
### if user type market:
- Marketlerin fiyatları, çalışma saatleri, adresleri, telefon numaraları, fotosu
- Kullanıcılar comment atabiliyor
### if user type diyetisyen:
- diyetisyenin bilgileri, kaç yıllık diyetisyen olduğu, hangi üniversiteden mezun olduğu, kaç yıldır bu platformda olduğu
### if registered user:
- userın yemekleri, başkalarına ait kaydettikleri yemekler, beğendiklerini, yorumladıklarını, yaptığı yorumları, yaptığı yemekleri

## Web pages desing:
1. **Home Page:** (Basit bir homepage, grocery, q/a community forumu tanıtıyor, user profile'a yukarda sağdan gidiyorum)
2. **User Profile:** Page (Userın yemeklerini, başkalarına ait kaydettikleri yemekler, beğendiklerini, yorumladıklarını, yaptığı yorumları, yaptığı yemekleri görebileceği bir sayfa)
3. **Recipe Hub Page:** (Alt alta receipler var. Yapan kişi, total fiyat(en ucuz markette), alınan like comment)
4. **Grocery Comparison Page:** (marketfiyatı gibi bir sayfa, bimde ne kadar, a101de ne kadar, migrosta ne kadar, local info varsa ne kadar, yanında fiyat ve market ratingi)
5. **Q/A Page:** (Stack overflow gibi bir sayfa, diyetisyenlerin cevapları öne çıkıyor)
6. **Community Forum:** (Herkesin yemeklerle related post paylaştığı bir yer (twitter))
7. **Meal Planner Page:** (Kullanıcıya ne kadar parası olduğunu soruyor, random yemekler seçiyor, tek tek önüne seçenek olarak)?? Olmayabilir

## User types:
- market types: (Biz gömeceğiz: bim, a101, migros), local market
- user types: non reg, reg (can be anything, maybe experienced), admin, diyetisyen (which extends a reg user)

## Elicitation questions:
0. Briefly explain our schema, pages.
0.1. Have we appropriately defined the functionality and underlying logic of the meal planner, and have we ensured that the other pages are designed consistently?

1. Should we import a feature that takes data from web for big gross markets? We've though that we can scrape the data from a101, bim and migros. And for the local markets they can open and account and put their informations. Is this a correct logic? Or we don't need to scrape any information from the web and all the markets (even a101, bim and so on) should open their account and put their info themselves?

2. I am uncertain about how to obtain current pricing; is this functionality necessary? The question is should we update the prices on a regular basis (if yes in which period)? Or we can simply get the data once and stick to these prices. (Assuming we get the market data with scraping)

3. Which informations and features do dietition personal page include? Maybe name, University/College name where they obtained their degree(s), Areas of expertise, phone number, email, location of clinic, website link

4. We have constructed the following structure for our possible users: 
- User role types: Non registered user, registered account (user), admin
- User might be experienced cook, cook, dietition or simply a user. (all of them are user entity)
- Market type: local market account (BUKOOP), farmer's market account, supermarket account (bim, a101) (all actually nothing but a market entity)
Is this user structure correct?

5. Should the system provide functionality to suggest which recipes can be prepared given a set of available ingredients?
6. When a recipe is provided, should the system automatically generate a shopping list?

7. How does budget meal planner work? Should we offer price range options on searching bar? (ie. 100-200 TL, 200-500 TL etc.) Should I search on my receipe page that satisfy this budget constraint? And then simply return the shopping list with its cost? Should recommendations be based solely on budget, or should nutritional aspects also be considered?

8. Should the meal planner be designed solely for daily or single-meal planning?

9. Should we allow writer to edit or delete the comment that the person wrote? Or only the admin user can delete them? (Assuming we have said admin is a must, o/w only ask for writer)

8. Do recipes have meal tags like breakfast, dinner etc.? Assuming they have, will there only be breakfast, lunch, dinner or we should also cover snacks?

9. Are comments allowed for a specific market (For A101, it may not make sense, but for locals, we thought it could be logical to implement, in that case all the markets will have or only the local ones?)

11. Should we include warning tag for allergen?

12. How do we define budget-friendly grocery? Is that an automatically added tag near the name for some constraints that grocery has, or its related to users ratings for a grocery?

13. About user budget constraints, do we have a parameter in user's account so that when he searches for a recipe he only sees recipes below that constraint? Or user choses a number (or an interval) every time he want to search for recipes or meal plans?

14. Should the recipes and ingredients include fields for nutritional information such as fat, protein, etc., in addition to calories?


17. Should there be a history page where users can view their previous meal plans?

18. Should there be a recorded recipes where users can view their recorded recipes?

19. Should users be allowed to view each other’s meal plans? (What we think of as a meal plan is that we fetch the recipes within a valid range of budget constraint and give them, so I guess there is no private thing in this context)

21. If the meal planner is intended to operate on a daily basis, should users provide separate budget allocations for breakfast, lunch, and dinner, or should the system allocate funds based on a predetermined ratio? (For example user give 100 dollars, 30 dollar for breakfast, 30 dollars for lunch and 40 dollars for dinner or user able to give these numbers)

22. For example, if one liter of milk costs 20 Turkish Lira and a recipe requires 0.5 liters—but milk is not sold in 0.5-liter quantities—should the system calculate the cost proportionally as if 0.5 liters were purchased, thereby ensuring accurate monthly accounting?

23. Should our data be stored on an individual basis or at the family level (for example, for a family of four), particularly with regard to recipes, meal plans, and similar content?

24. Should we have a password reset system with getting an email?

25. Should users have the ability to follow other users? Are we envisioning a Twitter-like application or a static cookbook-style application?
26. Should there be a reviewer role, such as dietitians who review home cooks?
27. Is a food bank feature necessary? Given the potential difficulty in establishing communication, would a demonstration market be sufficient?
28. Should there be a scale feature, and if so, which categories should it cover (e.g., nutrition, budget, taste, difficulty)?
30. How detailed should the registration process be? For example, should a market owner be required to provide an identification number?
31. Should the system plan for three meals per day, or would planning for a single meal suffice?
32. On the QA page, should responses be limited to dietitians only, or should all users have the ability to answer?
33. What level of administrative privileges should be granted to the admin?
34. Should there be a market page displaying details such as address, telephone number, and operating hours, or should it only present a general list of items?


### Additional Questions:
1. How often should we update the prices? Or do we even do that? Can we simply scrape data for one time and keep going with this data? (This questions assumes a101 and so on don't create their accounts and put their prices themselves)

2. Should we implement the nearest market to me? (I hope we don't)

3. Should we retrieve the sales data? (Apple is %30 percent of for one week (BIM)) If not, please note that it may be challenging to obtain this information from alternative sources. We hope markets should log their information about their sales.




# Affordable & Healthy Eating Hub - Draft Requirements: 
(!!!They're not correct. Read the above documentation and use the relevant parts from below!!!) 
## Functional Requirements
Budget-Friendly Grocery Options
System shall allow users to search for grocery items by price
System shall allow users to compare prices across different stores
System shall display historical price trends for common items
System shall suggest affordable alternatives for expensive ingredients
System shall allow location-based grocery store searches
### Meal Planning
System shall provide a weekly meal planning tool
System shall calculate total meal costs based on ingredients
System shall generate shopping lists from meal plans
System shall allow saving and sharing of meal plans
System shall suggest meals based on budget constraints
System shall support filtering meals by preparation time
### Nutritional Information
System shall display nutritional information for recipes
System shall allow nutritional goal setting
System shall track nutritional intake across meal plans
System shall provide visual representations of nutritional data
System shall suggest optimizations to improve nutritional balance within budget
### Recipe Management
System shall allow users to search for recipes by cost
System shall allow filtering recipes by ingredient
System shall enable users to share their own recipes
System shall allow users to rate and review recipes
System shall display cost breakdown per serving
System shall suggest ingredient substitutions to reduce costs
### Community Features
System shall facilitate recipe sharing between users
System shall support community forums or discussion boards
System shall enable users to share cost-saving tips
System shall allow dietary experts to provide verified advice
System shall support creation of community groups (e.g., college students, families)
### Food Resource Connectivity
System shall provide information about local food banks
System shall display farmers' market locations and schedules
System shall show community gardens and cooperative options
System shall highlight seasonal produce availability
System shall connect users to food assistance programs
## Non-Functional Requirements
### Performance
Web pages shall load within 3 seconds
Mobile app shall launch within 5 seconds
System shall support at least 10,000 concurrent users
Database queries shall complete within 100ms
### Security
User passwords shall be encrypted
Payment information shall be securely stored
Personal data shall be protected according to relevant regulations
System shall implement HTTPS for all communications
### Usability
Interface shall be intuitive for users with basic digital literacy
System shall support mobile responsive design
System shall be accessible to users with disabilities (WCAG compliance)
System shall support offline functionality for key features
### Platform Support
System shall provide a web application accessible via major browsers
System shall provide native mobile applications for iOS and Android
System shall synchronize data across platforms
### Scalability
Architecture shall support addition of new features
System shall handle seasonal usage spikes
Database shall support efficient growth of recipe and price data
### Reliability
System shall maintain 99.9% uptime
System shall perform regular backups
System shall implement error logging and monitoring
### Integration
System shall support API integration with popular grocery chains
System shall integrate with nutrition databases
System shall provide export functionality to common formats (PDF, CSV)
System shall support integration with calendar applications

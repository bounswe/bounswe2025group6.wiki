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

## Elicition questions:
1. Should we import a feature that takes data from web for big gross markets?
- find and compare local market pricingsi doğru mu anladık (a101, bim, migros bunları netten scrapele, diğerleri kendi account açsın)

2. Which informations and features do dietition personal page include?
- diyetisyen detayları (hangi infolar olmalı)

3. What are the differences between registered and non-registered page display?
- user rolelarda, non register, registered  account, admin, 
local market hesapları -> kendi fiyatlarını koyabilecek
farmer's market account -> same, 

4. How often should we update the prices?
- ürün fiyatlarının güncelliği

5. How does budget meal planner work? Should we offer price range options on searching bar? (ie. 100-200 TL, 200-500 TL etc.)
- budgetmeal planner with shopping lists ne demek? 100 liram var bana ne yemeklere yapabilirsin diyecek.
Gidip personal receipes de get atçam. Gelenlerden seçecek ya da random seççem. Sonra listeyi parasıyla vericem kullanıcıya.

6. Should we allow writer to edit or delete the comment that the person wrote?
- Receiplere comment kısımları koyduk, sadece admin mi silsin, oluşturan kişi de silebilmeli mi?

7. Do receipes have meal tags like breakfast, dinner etc.?
- ara öğün diye bir şey lazım mı? Kahvaltı, öğlen yemeği, akşam yemeği mi?

8. What are the roles in database? Admin, user, grocery owner?
- admin lazım mı, genel izlemek için

9. Are comments allowed for a specific market and its items?
- market structureları comment almalı mı? (a101'i falan ben admin ekleyecek localler kendi hesaplarını açacak)

10. Should we implement the nearest market to me? (I hope we don't)
- adresime yakın marketlere ihtiyacım var mı, bence olmamalı, zor

11. Warning tag for allergen?
- alerjenler vesaire yemekler için

12. How do we define budget-friendly grocery? Is that an automatically added tag near the name for some constarints that grocery has, or users can vote for a grocery?
- user budget constraints her seferinde mi seçmeli profilde mi olsun, yada profilde bir sayı olsun, her seferinde o gelsin, opsiyonel değiştirilebilsin eğer o sefer aşacaksa

13. Should the dishes and ingredients include fields for nutritional information such as fat, protein, etc., in addition to calories?
14. Should we retrieve the sales data? If not, please note that it may be challenging to obtain this information from alternative sources.
15. I am uncertain about how to obtain current pricing; is this functionality necessary?
16. Should the system provide functionality to suggest which dishes can be prepared given a set of available ingredients?
17. Should there be a history page where users can view their previous meals?
18. Should users be allowed to view each other’s meal lists?
19. Should the meal planner operate on a daily basis, or should it allow users to select meals based on a specific budget (for example, for dinner)?
20. If the meal planner is intended to operate on a daily basis, should users provide separate budget allocations for breakfast, lunch, and dinner, or should the system allocate funds based on a predetermined ratio?
21. For example, if one liter of milk costs 20 Turkish Lira and a recipe requires 0.5 liters—but milk is not sold in 0.5-liter quantities—should the system calculate the cost proportionally as if 0.5 liters were purchased, thereby ensuring accurate monthly accounting?
22. Have we appropriately defined the functionality and underlying logic of the meal planner, and have we ensured that the other pages are designed consistently?
23. Will the meal planner be designed solely for daily or single-meal planning, or should it also include a weekly planning option?
24. Should our data be stored on an individual basis or at the family level (for example, for a family of four), particularly with regard to recipes, meal plans, and similar content?

- yemekler ve malzemelerin kalori dışındaki yağ, protein vs gibi fieldları olmalı mı
- saleleri çekmeli miyiz, çekmesek pls. (nerden bulcaz bilmiyom zor olur)
- Güncel pricing nasıl alcaz bilmiyom, gerekli mi?
- elimde bu malzemeler var, hangi yemekleri yapabilirim olsun mu?
- kullanıcıların önceki yemeklerinin tutulduğu bir history sayfası olmalı mı?
- userlar birbirleinin yemek listelerine bakabilir mi?
- meal planner dediğim şey günlük mü olacak direkt? Yoksa akşam yemeği seçicem şu kadar param var mı?
- eğer meal planner günlükse, kahvaltı öğlen yemeği ve akşam yemeği için fiyatları kullanıcıdan mı alacağım? 3'e bölmek kötü gibi (bir oran bulup ona göre mi bölelim)
- markette sütün litresi 20 tl. Ve benim receipe için 0.5 litre süt laızm. 0.5 litre süt satılmıyor?? Bölüp sanki alabiliyormuş gibi fiyatını mı vereyim. 
Çünkü açlıktan ölmüyorsa alabilir ay sonunda hesabı düzgün tutulmuş olacak çünkü I guess idk.
- Meal planner dediğim şey çalışma mantığını düzgün mü kurmuşuz, diğer sayfalar düzgün mü soralım
- Meal planner sadece günlük veya bir öğün için mi olacak? Haftalık da olmalı mı?
- Should we have a password reset system with getting an email?
- Should we store our data per one person or per family (4 people for example)? For recipes, meal plans, etc.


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

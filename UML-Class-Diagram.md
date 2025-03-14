```mermaid
classDiagram

  class RegisteredUser {
    +username: String
    +email: String
    +password: String
    +profilePhoto: Media
    +dietaryPreferences: List<String>
    +notificationPreferences: Map<String, Boolean>
    +profileVisibility: String
    +viewRecipes()
    +followedUsers: List<RegisteredUser>
    +followerUsers: List<RegisteredUser>
    +ratedRecipes: List<Recipe,Double,Double>
    +bookmarkRecipes: List<Recipe>
    +likedRecipes: List<Recipe>
    +createProfile()
    +createRecipe()
    +applyForHomeCook()
    +editProfile()
    +followUser(RegisteredUser)
    +unFollowUser(RegisteredUser)
    +createDiscussion()
    +makeForumComment()
    +bookmarkRecipe(Recipe)
    +bookmarkMealPlan(MealPlan)
    +submittedRecipes: List<Recipe>
    +commentOnRecipe(Recipe)
    +likeRecipe(Recipe)
    +rateRecipe(Recipe, String, int)
    +askQuestion(String)
    +createMealPlan()
    +deleteAccount()
    +changeUsername(String)
    +changePassword(String)
  }
  
  class NonRegisteredUser {
    +register()
    +signIn()
    +forgotPassword()
    +viewTermsAndPrivacyPolicy()
  }
  
  class Discussion {
    +Title: String
    +initiatorUser: RegisteredUser
    +commentList: List<Comment>
    +deleteDiscussion(Discussion)
  }
  
  class HomeCook {
    +experienceLevel: Integer
    +isExperiencedCook: Boolean
    +checkExperiencedStatus()
  }
  HomeCook --|> RegisteredUser
  
  class Dietitian {
    +verificationDocument: Media
    +professionalInfo: Map<String, String>
    +nutritionTips: List<NutritionTip>
    +clinicLocation: String
    +website: String
    +provideNutritionAdvice()
    +createMealPlan()
    +rateRecipeHealthiness(Recipe, int)
    +answerQuestion(Question)
    +manageProfessionalDashboard()
    +verifyAccount()
    +changeApplicationStatus(cookApplication)
  }
  Dietitian --|> RegisteredUser
  
  class Admin {
    +manageUserAccounts()
    +approveContent()
    +editContent()
    +removeContent()
    +updateLocalResourceListings()
    +handleReportedContent()
    +banUser(RegisteredUser)
  }
  Admin --|> RegisteredUser
  
  class Recipe {
    +id: String
    +name: String
    +ingredients: List<Ingredient>
    +steps: List<String>
    +costPerServing: double
    +prepTime: int
    +cookTime: int
    +difficultyRating: double
    +tasteRating: double
    +healthRating: double
    +mealType: String
    +mediaFiles: List<Media>
    +comments: List<Comment>
    +likes: int
    +creator: RegisteredUser
    +isApproved: boolean
    +isFeatured: boolean
    +calculateCost()
    +displaySteps()
    +checkAllergens()
    +addComment(Comment)
    +addLike()
    +removeLike()
    +updateRating(String, int)
  }


  class Ingredient {
    +id: String
    +name: String
    +quantity: double
    +unit: String
    +category: String
    +allergens: List<String>
    +dietaryInfo: List<String>
    +displayInfo()
  }

  class MealPlan {
    +id: String
    +name: String
    +creationDate: Date
    +timeframe: String
    +meals: Map<Date, Map<String, Recipe>>
    +totalCost: double
    +owner: RegisteredUser
    +visibility: String
    +shoppingList: ShoppingList
    +generateShoppingList()
    +calculateTotalCost()
    +addRecipe(Date, String, Recipe)
    +removeRecipe(Date, String)
    +checkBudgetWarning(double)
    +shareWithFollowers()
  }

  class ShoppingList {
    +id: String
    +items: List<Ingredient>
    +totalCost: double
    +retailers: List<Market>
    +mealPlan: MealPlan
    +calculateTotalCost()
    +suggestRetailers()
    +optimizeByPrice()
    +checkAllergens()
  }

  class Comment {
    +id: String
    +content: String
    +timestamp: Date
    +author: RegisteredUser
    +targetRecipe: Recipe
    +edit(String)
    +delete()
  }

  class Media {
    +id: String
    +type: String
    +url: String
    +caption: String
    +uploadDate: Date
    +uploader: RegisteredUser
    +display()
  }

  class Market {
    +id: String
    +name: String
    +type: String
    +location: String
    +contactInfo: String
    +productList: List<Ingredient, double>
    +updateProductPrices()
    +displayMarketInfo()
  }

  class Question {
    +id: String
    +title: String
    +content: String
    +timestamp: Date
    +author: RegisteredUser
    +answers: List<Answer>
    +tags: List<String>
    +askQuestion()
    +displayQuestion()
    +addAnswer(Answer)
  }

  class Answer {
    +id: String
    +content: String
    +timestamp: Date
    +author: Dietitian
    +question: Question
    +provideAnswer()
    +displayAnswer()
  }

  class NutritionTip {
    +id: String
    +title: String
    +content: String
    +dietaryFocus: List<String>
    +author: Dietitian
    +creationDate: Date
    +verified: boolean
    +displayTip()
  }

  class Flag {
    +id: String
    +contentReference: Object
    +reason: String
    +reporter: RegisteredUser
    +timestamp: Date
    +status: String
    +reportContent()
    +updateStatus(String)
  }

  class CookApplication {
    +recipeList: List<Recipe>
    +userName: String
    +applicationStatus: String
    +checkApplicationStatus()
  }

  class AuthenticationSystem {
    +validateCredentials(String, String): boolean
    +hashPassword(String): String
    +generateResetToken(): String
    +verifyEmail(String): boolean
    +logIn(String, String): boolean
    +logOut(): void
  }

  class NotificationSystem {
    +notifyUser(RegisteredUser, String)
    +createNotification(String, String)
    +sendEmailNotification(String, String)
    +manageUserPreferences(RegisteredUser)
  }

  class SearchSystem {
    +searchIngredients(String, List<Filter>): List<Ingredient>
    +searchNutritionTips(String, List<Filter>): List<NutritionTip>
    +searchRecipes(String, List<Filter>): List<Recipe>
    +searchMarkets(String, List<Filter>): List<Market>
    +searchUsers(String): List<RegisteredUser>
    +filterResults(List<Object>, List<Filter>): List<Object>
  }

  class Database {
    - users: List<User>
    - recipes: List<Recipe>
    - comments: List<Comment>
    - mealPlans: List<MealPlan>
    - shoppingLists: List<ShoppingList>
    - markets: List<Market>
  }

  RegisteredUser "1" -- "*" Recipe : creates >
  RegisteredUser "1" -- "*" MealPlan : owns >
  RegisteredUser "1" -- "*" Comment : writes >
  RegisteredUser "*" -- "*" RegisteredUser : follows >
  RegisteredUser "1" -- "*" Question : asks >
  RegisteredUser "1" -- "*" Media : uploads >
  RegisteredUser "1" -- "*" Flag : reports >
  RegisteredUser "1" -- "*" CookApplication: applies >
  RegisteredUser "1" -- "*" Discussion : creates >

  Recipe "*" -- "*" Ingredient : contains >
  Recipe "1" -- "*" Comment : receives >
  Recipe "*" -- "*" MealPlan : included in >
  Recipe "*" -- "*" Media : illustrated by >

  MealPlan "1" -- "1" ShoppingList : generates >

  Dietitian "1" -- "*" Answer : provides >
  Dietitian "1" -- "1" Media: includes >
  Dietitian "1" -- "*" NutritionTip : authors >

  Question "1" -- "*" Answer : receives >

  Ingredient "*" -- "*" Market : sold at >
  Dietitian "1" -- "*" CookApplication: handles >
  Admin "1" -- "*" Flag : handles >
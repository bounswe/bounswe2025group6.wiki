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
```mermaid
classDiagram

class Dietitian {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +certification_url: varchar(200)
}

class HealthRating {
  +id: bigint <<PK>>
  +comment: longtext
  +timestamp: datetime(6)
  +recipe_id: bigint <<FK>>
}

class LoginAttempt {
  +id: bigint <<PK>>
  +timestamp: datetime(6)
  +user_id: bigint <<FK>>
}

class PasswordResetCode {
  +id: bigint <<PK>>
  +email: varchar(254)
  +created_at: datetime(6)
  +code: varchar(12)
}

class PasswordResetToken {
  +id: bigint <<PK>>
  +email: varchar(254)
  +created_at: datetime(6)
  +token: varchar(255)
}

class RecipeRating {
  +id: bigint <<PK>>
  +timestamp: datetime(6)
  +recipe_id: bigint <<FK>>
  +user_id: bigint <<FK>>
  +difficulty_rating: int
}

class RegisteredUser {
  +id: bigint <<PK>>
  +username: varchar(150)
  +email: varchar(254)
  +is_active: tinyint(1)
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +recipeCount: int
  +typeOfCook: varchar(255)
}

class UserBookmarkRecipe {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +recipe_id: bigint <<FK>>
  +registereduser_id: bigint <<FK>>
}

class UserFollow {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
}

class UserLikedRecipe {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +recipe_id: bigint <<FK>>
  +registereduser_id: bigint <<FK>>
}

class ForumPost {
  +id: bigint <<PK>>
  +title: varchar(255)
  +body: longtext
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
}

class ForumPostComment {
  +id: bigint <<PK>>
  +comment: longtext
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +post_id: bigint <<FK>>
}

class ForumPostCommentVote {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +comment_id: bigint <<FK>>
}

class ForumPostVote {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +post_id: bigint <<FK>>
}

class Ingredient {
  +id: bigint <<PK>>
  +name: varchar(255)
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
}

class WikidataInfo {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +url: varchar(255)
}

class Answer {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +question_id: bigint <<FK>>
}

class AnswerVote {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +answer_id: bigint <<FK>>
}

class Question {
  +id: bigint <<PK>>
  +title: varchar(255)
  +body: longtext
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
}

class QuestionVote {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +question_id: bigint <<FK>>
}

class Recipe {
  +id: bigint <<PK>>
  +title: varchar(255)
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +prep_time: int
  +cook_time: int
  +calories: int
  +cost_per_serving: double
  +difficulty_rating: int
}

class RecipeIngredient {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +recipe_id: bigint <<FK>>
}

class RecipeLike {
  +id: bigint <<PK>>
  +created_at: datetime(6)
  +updated_at: datetime(6)
  +deleted_on: datetime(6)
  +recipe_id: bigint <<FK>>
  +user_id: bigint <<FK>>
}

class Report {
  +id: bigint <<PK>>
  +object_id: bigint
  +report_type: varchar(50)
  +status: varchar(50)
  +created_at: datetime(6)
}

RegisteredUser "1" --> "0..*" Dietitian : registered_user_id
RegisteredUser "1" --> "0..*" HealthRating : dietitian_id
Recipe "1" --> "0..*" HealthRating : recipe_id
RegisteredUser "1" --> "0..*" LoginAttempt : user_id
Recipe "1" --> "0..*" RecipeRating : recipe_id
RegisteredUser "1" --> "0..*" RecipeRating : user_id
Recipe "1" --> "0..*" UserBookmarkRecipe : recipe_id
RegisteredUser "1" --> "0..*" UserBookmarkRecipe : registereduser_id
RegisteredUser "1" --> "0..*" UserFollow : from_registereduser_id
RegisteredUser "1" --> "0..*" UserFollow : to_registereduser_id
Recipe "1" --> "0..*" UserLikedRecipe : recipe_id
RegisteredUser "1" --> "0..*" UserLikedRecipe : registereduser_id
RegisteredUser "1" --> "0..*" ForumPost : author_id
ForumPost "1" --> "0..*" ForumPostComment : post_id
RegisteredUser "1" --> "0..*" ForumPostComment : author_id
ForumPostComment "1" --> "0..*" ForumPostCommentVote : comment_id
RegisteredUser "1" --> "0..*" ForumPostCommentVote : user_id
ForumPost "1" --> "0..*" ForumPostVote : post_id
RegisteredUser "1" --> "0..*" ForumPostVote : user_id
Ingredient "1" --> "0..*" WikidataInfo : ingredient_id
RegisteredUser "1" --> "0..*" Question : author_id
Question "1" --> "0..*" Answer : question_id
RegisteredUser "1" --> "0..*" Answer : author_id
Answer "1" --> "0..*" AnswerVote : answer_id
RegisteredUser "1" --> "0..*" AnswerVote : user_id
Question "1" --> "0..*" QuestionVote : question_id
RegisteredUser "1" --> "0..*" QuestionVote : user_id
RegisteredUser "1" --> "0..*" Recipe : creator_id
Recipe "1" --> "0..*" RecipeIngredient : recipe_id
Ingredient "1" --> "0..*" RecipeIngredient : ingredient_id
Recipe "1" --> "0..*" RecipeLike : recipe_id
RegisteredUser "1" --> "0..*" RecipeLike : user_id
RegisteredUser "1" --> "0..*" Report : reported_by_id
```

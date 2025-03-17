# Sequence Diagrams

<details>
<summary>Log in*</summary>

```mermaid
sequenceDiagram

actor User as Personal User

participant System as AuthenticationSystem

User ->> System : login(username,password)

activate System

System -->> System : h = hashPassword(password)

System ->> Database : query(username, h)

activate Database

Database -->> System : status

deactivate Database

alt response == FOUND

System -->> User : response

else response != FOUND

System -->> User : response

deactivate System
end
```
</details>

<details>
<summary>Register*</summary>

```mermaid
sequenceDiagram

actor User as Non-Registered User

User ->> NonRegisteredUser : register(username,password,email)

activate NonRegisteredUser


NonRegisteredUser -->> NonRegisteredUser : response = validateEmail(email)

alt response == true

NonRegisteredUser ->> AuthenticationSystem : hashPassword(password)

activate AuthenticationSystem

AuthenticationSystem -->> NonRegisteredUser : h

deactivate AuthenticationSystem

NonRegisteredUser ->>  Database : add(username, h ,email)

activate Database

Database -->> NonRegisteredUser : status

deactivate Database

NonRegisteredUser -->> User : response

else response == false

NonRegisteredUser -->> User : response

deactivate NonRegisteredUser
end
```
</details>

<details>
<summary>Rate Health Score of a Recipe*</summary>

```mermaid
sequenceDiagram

actor User as Dietitian (User)


User ->> Dietitian : rateRecipeHealthiness(recipe, score)

activate Dietitian

participant R as recipe : Recipe

Dietitian ->> R : updateRating("health", score)
activate R

R ->> Database : update(recipe.id, recipe.healthRating)

activate Database

Database -->> R : status

deactivate Database

R -->> Dietitian : response

deactivate R

Dietitian -->> User : response

deactivate Dietitian
```
</details>

*: In these diagrams, error/exception handling due to reasons unrelated to the user input are omitted for the sake of simplicity.

<details>
<summary> Like A Recipe</summary>

```mermaid
sequenceDiagram
actor U as User (logged in)
participant RU as RegisteredUser
participant R as Recipe
participant DB as Database

Note over RU: RU.likedRecipes: List<Recipe>
Note over R: R.likes: int

U->>RU: likeRecipe(Recipe)
alt Recipe NOT in RU.likedRecipes
    RU->>DB: likedRecipes.add(Recipe)
    DB-->>RU: {status, result}
    alt status = success
        RU->>DB: addLike(Recipe)
        DB-->>RU: {status, result}
        alt status = success
            Note over RU: Recipe added and R.likes incremented
        else status = failure
            Note over RU: Failed to update recipe likes
        end
    else status = failure
        Note over RU: No changes made to R.likes
    end
else Recipe ALREADY in RU.likedRecipes
    Note over RU: No DB update required
end
```
</details>
<details>
<summary> Follow A User </summary>

```mermaid
sequenceDiagram
actor U as User (logged in)
participant RU as RegisteredUser (Follower)
participant TU as RegisteredUser (Target)
participant DB as Database
Note over RU: RU.followedUsers: List<RegisteredUser>
Note over TU: TU.followerUsers: List<RegisteredUser>
U->>RU: followUser(TU)
alt TU NOT in RU.followedUsers
    RU->>DB: updateFollowRecords(RU, TU)
    DB-->>RU: {status, result}
    alt status = success
        RU->>RU: followedUsers.add(TU)
        TU->>TU: followerUsers.add(RU)
        Note over RU: Follow relationship established
    else status = failure
        Note over RU: Failed to establish follow relationship
    end
else TU ALREADY in RU.followedUsers
    Note over RU: Follow relationship exists
end

```
</details><details>
<summary> Delete A Recipe Comment</summary>

```mermaid
sequenceDiagram
participant RU as RegisteredUser
participant RC as RecipeComment
participant R as Recipe
participant DB as Database
Note over RC: RC.author: RegisteredUser  
Note over R: R.comments: List<RecipeComment>

RU->>RC: deleteRecipeComment()
RC->>DB: delete()  // Persist deletion of RC
DB-->>RC: {status, result}
alt status = success
    Note over R: RC removed from R.comments
    Note over RU: Comment deletion successful
else status = failure
    Note over RU: Comment deletion failed
end

```
</details>
<details>
<summary> Post a Question (Draft) </summary>

```mermaid
sequenceDiagram
    actor U as User
    participant RU as RegisteredUser
    participant Q as Question
    participant DB as Database
    
    Note over RU: RU.askedQuestions : List<Question>
    Note over Q: Q.id, Q.title, Q.content, Q.timestamp, etc.

    U->>RU: askQuestion(title, content, tags)
    alt question is VALID
        RU->>Q: createQuestion(title, content, tags)
        Note over Q: sets Q.author = RU<br/>assigns Q.id, Q.timestamp, etc.
        Q->>DB: saveQuestion(Q)
        DB-->>RU: {status}
        alt status = success
            RU->>RU: askedQuestions.add(Q)
            Note over RU: Q added to askedQuestions
        else status = failure
            
            Note over RU: rollback changes
            RU->>RU: show error "Question could not be posted"
        end
    else question is INVALID
        RU->>RU: show error "Invalid question data"
    end


```
</details>
<details>
<summary> Rate Taste/Difficulty Score (Draft) </summary>

```mermaid
sequenceDiagram
    actor U as User
    participant RU as RegisteredUser
    participant R as Recipe
    participant DB as Database

    Note over RU: RU.ratedRecipes : Map<Recipe, (tasteScore, difficultyScore)>
    Note over R: R.tasteScore : double<br/>R.difficultyScore : double<br/>R.numberOfRatings : int

    U->>RU: rateRecipe(R, taste, difficulty)
    alt R NOT in RU.ratedRecipes
        RU->>R: addRating(taste, difficulty)
        Note over R: updates aggregate ratings<br/>e.g., R.tasteScore, R.difficultyScore
        R->>DB: updateRecipeRating(R.id, R.tasteScore, R.difficultyScore)
        DB-->>RU: {status, result}
        alt status = success
            RU->>RU: ratedRecipes.put(R, [taste, difficulty])
            Note over RU: first time rating stored
        else status = failure
            Note over RU: rollback changes if needed
            RU->>RU: show error "Rating could not be recorded"
        end
    else R ALREADY in RU.ratedRecipes
        RU->>R: updateRating(taste, difficulty)
        Note over R: recalculates R.tasteScore, R.difficultyScore
        R->>DB: updateRecipeRating(R.id, R.tasteScore, R.difficultyScore)
        DB-->>RU: {status, result}
        alt status = success
            RU->>RU: ratedRecipes.replace(R, [taste, difficulty])
            Note over RU: updated rating stored
        else status = failure
            Note over RU: rollback changes if needed
            RU->>RU: show error "Rating could not be updated"
        end
    end


```
</details>
<details>
<summary> Filter Recipes (Draft) </summary>

```mermaid
sequenceDiagram
    actor U as User
    participant RU as RegisteredUser
    participant DB as Database



    U->>RU: filterRecipes(criteria)
    RU->>DB: findRecipesByCriteria(criteria)
    alt Matching recipes found
        DB-->>RU: {result}
        RU->>RU: process/filter/sort results (optional)
        RU-->>U: {result}
    else NO matching recipes found
        DB-->>RU: {empty list}
        RU->>RU: show "No matching recipes found"
    end

```
</details>
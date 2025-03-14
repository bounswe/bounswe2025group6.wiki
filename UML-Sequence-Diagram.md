# Sequence Diagrams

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
    alt question is valid
        RU->>Q: createQuestion(title, content, tags)
        Note over Q: sets Q.author = RU<br/>assigns Q.id, Q.timestamp, etc.
        Q->>DB: saveQuestion(Q)
        alt DB returns success
            DB-->>Q: success
            RU->>RU: askedQuestions.add(Q)
            Note over RU: Q added to askedQuestions
        else DB returns failure
            DB-->>Q: failure
            Note over Q: rollback changes
            RU->>RU: show error "Question could not be posted"
        end
    else question is invalid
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
    alt Recipe NOT in RU.ratedRecipes
        RU->>R: addRating(taste, difficulty)
        Note over R: updates aggregate ratings<br/>e.g., R.tasteScore, R.difficultyScore
        R->>DB: updateRecipeRating(R.id, R.tasteScore, R.difficultyScore)
        alt DB returns success
            DB-->>R: success
            RU->>RU: ratedRecipes.put(R, [taste, difficulty])
            Note over RU: first time rating stored
        else DB returns failure
            DB-->>R: failure
            Note over R: rollback changesa if needed
            RU->>RU: show error "Rating could not be recorded"
        end
    else Recipe ALREADY in RU.ratedRecipes
        RU->>R: updateRating(taste, difficulty)
        Note over R: recalculates R.tasteScore, R.difficultyScore
        R->>DB: updateRecipeRating(R.id, R.tasteScore, R.difficultyScore)
        alt DB returns success
            DB-->>R: success
            RU->>RU: ratedRecipes.replace(R, [taste, difficulty])
            Note over RU: updated rating stored
        else DB returns failure
            DB-->>R: failure
            Note over R: rollback changes if needed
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
    participant R as Recipe

    Note over R: R includes properties like name, difficulty,<br/>rating, ingredients, etc.

    U->>RU: filterRecipes(criteria)
    RU->>DB: findRecipesByCriteria(criteria)
    alt Matching recipes found
        DB-->>RU: list of matching R
        RU->>RU: process/filter/sort results (optional)
        RU-->>U: display matched recipes
    else No recipes found
        DB-->>RU: empty list
        RU->>RU: show "No matching recipes found"
    end

```
</details>
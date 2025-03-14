- **Like A Recipe**
    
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

- **Delete A Comment**

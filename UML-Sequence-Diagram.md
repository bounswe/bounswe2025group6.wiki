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
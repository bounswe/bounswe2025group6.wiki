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

Database -->> System : response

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
<summary> Like A Post</summary>

```mermaid
sequenceDiagram
    actor U as User (logged in)
    participant RU as RegisteredUser
    participant FP as ForumPost
    participant FPV as ForumPostVote
    participant DB as Database

    Note over FP: FP.upvote_count: int
    Note over FPV: FPV.user, FPV.post, FPV.vote_type

    U->>RU: upvotePost(FP)
    RU->>FPV: checkExistingVote(RU, FP)
    FPV->>DB: query vote by user and post
    DB-->>FPV: {existingVote}
    
    alt existingVote is null
        RU->>FPV: createVote(RU, FP, 'up')
        FPV->>DB: insert new vote record
        DB-->>FPV: {status: success}
        FPV-->>RU: {status: success}
        RU->>FP: incrementUpvote()
        FP->>DB: update upvote_count++
        DB-->>FP: {status: success}
        FP-->>RU: {status: success}
        RU->>U: show "Post upvoted successfully"
    else existingVote.vote_type == 'up'
        RU->>FPV: removeVote(RU, FP)
        FPV->>DB: delete vote record
        DB-->>FPV: {status: success}
        FPV-->>RU: {status: success}
        RU->>FP: decrementUpvote()
        FP->>DB: update upvote_count--
        DB-->>FP: {status: success}
        FP-->>RU: {status: success}
        RU->>U: show "Upvote removed successfully"
    else existingVote.vote_type == 'down'
        RU->>FPV: updateVote(RU, FP, 'up')
        FPV->>DB: update vote record to 'up'
        DB-->>FPV: {status: success}
        FPV-->>RU: {status: success}
        RU->>FP: incrementUpvote() + decrementDownvote()
        FP->>DB: update upvote_count++, downvote_count--
        DB-->>FP: {status: success}
        FP-->>RU: {status: success}
        RU->>U: show "Vote changed to upvote successfully"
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

    U->>RU: followUser(TU)
    RU->>DB: followUser(RU, TU)
    DB-->>RU: {status}
    alt status = success
        RU->>RU: followedUsers.add(TU)
        TU->>TU: followerUsers.add(RU)
        RU->>U: show "Successfully followed user"
    else status = failure
        RU->>U: show "Failed to follow user"
    end





```
</details><details>
<summary> Delete A Post Comment</summary>

```mermaid
sequenceDiagram
    actor U as User (logged in)
    participant RU as RegisteredUser
    participant FP as ForumPost

    participant DB as Database

    U->>RU: navigateCommunityForum()
    RU->>FP: showForumPost(postID)
    FP->>DB: deletePostComment(commentID)
    DB-->>FP: {status}
    alt status = success
        FP->>DB: removeComment(commentID)
        DB->>U: show "Comment deleted successfully"
    else status = failure
        FP->>U: show "Failed to delete comment"
    end




```
</details>
<details>
<summary> Post a Question </summary>

```mermaid
sequenceDiagram
    actor U as User
    participant RU as RegisteredUser
    participant Q as Question
    participant DB as Database
    
    Note over RU: RU.askedQuestions : List<Question>
    Note over Q: Q.id, Q.title, Q.content, Q.timestamp, etc.

    U->>RU: askQuestion(title, content)
    alt question is VALID
        RU->>Q: construct Question(title, content, RU)
        Note over Q: sets Q.author = RU<br/>assigns Q.id, Q.timestamp, etc.
        Q->>DB: saveQuestion(Q)
        DB-->>RU: {status}
        alt status = success
            RU->>RU: askedQuestions.add(Q)
            Note over RU: Q added to askedQuestions
            RU-->>U: show "Question successfully added"
        else status = failure
            
            Note over RU: rollback changes
            RU-->>U: show error "Question could not be posted"
        end
    else question is INVALID
        RU-->>U: show error "Invalid question data"
    end

```
</details>
<details>
<summary> Rate Taste/Difficulty Score </summary>

```mermaid
sequenceDiagram
    actor U as User
    participant RU as RegisteredUser
    participant R as Recipe
    participant DB as Database

    Note over RU: RU.ratedRecipes : List<Recipe>
    Note over R: R.tasteScore : double<br/>R.difficultyScore : double<br/>R.numberOfRatings : int

    U->>RU: rateRecipe(R, category, rate)
    RU->>R: updateRating(category, rate)
    Note over R: updates aggregate ratings<br/>e.g., R.tasteScore, R.difficultyScore
    R->>DB: updateRecipeRating(R.id, R.tasteScore, R.difficultyScore)
    DB-->>R: {status}
    R-->>RU: {status}
    alt status = success
        alt R NOT in RU
            RU->>RU: ratedRecipes.put(R)
            Note over RU: first time rating stored
        else R ALREADY in RU
            Note over RU: no changes needed on RU
        end
        RU-->>U: show "Rating successfully recorded"
    else status = failure
        Note over RU: rollback changes if needed
        RU-->>U: show error "Rating could not be recorded"
    end



```
</details>
<details>
<summary> Filter Recipes </summary>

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
        RU-->>U: {empty list}
        Note over U: No matching recipes found
    end

```
</details>
<details>
<summary>Report A Comment</summary>

```mermaid
sequenceDiagram
    actor User as User (Logged In)
    participant RU as RegisteredUser
    participant RS as ReportingService
    participant FC as ForumComment
    participant DB as Database

    Note over User,DB: Scenario: Report a Forum Comment

    User->>+RU: reportComment(commentId, reportType)
    RU->>+RS: createReport(commentId, reporter, reportType)
    
    Note right of RS: 1. Validate Comment Existence
    RS->>+DB: getCommentById(commentId)
    DB-->>-RS: commentObject
    
    alt commentObject == NULL
        RS-->>RU: {status: "error", message: "Comment not found"}
    else commentObject FOUND
        Note right of RS: 2. Save the Report
        RS->>+DB: saveNewReport(commentId, reporter, reportType)
        DB-->>-RS: {reportStatus, reportId}
        
        alt reportStatus == "success"
            Note right of RS: 3. Update Comment Count
            RS->>+FC: incrementReportCount(commentId)
            FC->>+DB: updateCommentReportCount()
            DB-->>-FC: status
            deactivate FC
            RS-->>RU: {status: "success", message: "Report submitted"}
        else reportStatus == "failure"
            RS-->>RU: {status: "error", message: "Failed to save report"}
        end
    end
    
    deactivate RS
    
    alt status == "success"
        RU-->>User: show "Report Submitted Successfully"
    else status == "error"
        RU-->>User: show error message
    end
    
    deactivate RU
```
</details>
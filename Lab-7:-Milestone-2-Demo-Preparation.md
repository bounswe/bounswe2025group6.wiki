## Demo data strategy

This section is prepared by **Celil** and **Seyit**. Both are responsible for creating the demo database from a clean, zero-state environment and ensuring all demo accounts, recipes, and community interactions are populated in a consistent and realistic way.

We will begin by fully resetting the database, since previous manual insertions caused inconsistencies (for example, Ali appearing to have two uploaded recipes even though he has none). After resetting, **all demo data will be created through the actual application interfaces**, not through direct database manipulation. This guarantees realistic behavior and consistency across both platforms.

Recipe content will be generated manually where appropriate, and expanded using **LLM-assisted generation** to obtain more variety and depth when needed. Every recipe will include complete metadata: ingredients, preparation steps, timing, tags, and difficulty levels. For recipe images, we will either fetch suitable real images or generate missing ones via our LLM image tools, ensuring every recipe has a high-quality visual.

All users that appear in the demo will be created through the standard registration flow. These will be real accounts created by team members. During the demo, we will **log into these actual accounts**, rather than switching personas artificially. Their activity (uploaded recipes, comments, upvotes, reports, etc.) will naturally appear under their profiles because it was created through the platform itself.

Community content will be populated realistically: users will comment on posts, upvote and downvote content, report problematic items, and create a small amount of low-quality or spam-like posts to demonstrate moderation behavior. All of this will be done via the UI to ensure clean data consistency and system reliability.

By generating all demo data through the application and supplementing missing assets with LLM tools, we will provide a coherent, realistic dataset that accurately represents the system's capabilities and avoids inconsistencies during the final presentation.


## Demo cases

This section is also prepared by **Celil** and **Seyit**, based on the clean, fully reset database populated through the application’s actual flows.

The demo cases will represent realistic end-to-end usage scenarios, each tied directly to real accounts created by team members. These cases will represent everyday user behavior and will highlight how the platform handles core functionalities.

Planned demo cases include:

- **Recipe creation case:** A team member’s account uploads a new recipe with image, description, tags, and steps. The UI will show validation, previewing, and final publishing.
- **Recipe browsing case:** Demonstrating category browsing, search, filters, and navigation to individual recipe pages.
- **Community interaction case:** Users comment on posts, upvote/downvote, and show dynamic engagement changes.
- **Moderation case:** A low-quality or spam-like post is reported by another user, showing how reporting flows behave.
- **Profile-related case:** Viewing a team member’s profile to see their uploaded recipes, interactions, and saved items.
- **Cross-platform consistency case:** Demonstrating that actions performed on one platform (mobile or web) reflect properly on the other.

All demo cases rely solely on data created through the real user interfaces, ensuring natural rendering and consistent behavior across the shared presentation device. These scenarios will collectively demonstrate content creation, discovery, community interaction, moderation handling, and stable cross-platform functionality.

## Demo plan (presentation flow, key scenarios)

    ...

## Status of software requirements compliance

    All requirements are covered except [these requirements.](https://github.com/bounswe/bounswe2025group6/wiki/Not-Covered-Requirements)
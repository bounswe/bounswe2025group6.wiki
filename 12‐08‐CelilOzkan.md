## 📝 Work Completed This Week

### Issues Created
- Issue [#663](https://github.com/bounswe/bounswe2025group6/issues/663): Created Lab 9 Report document where we put what've done in the Lab session.
- Issue [#674](https://github.com/bounswe/bounswe2025group6/issues/674): Adding diet info to already existing filtering logic in meal planner. Diet info is the tags for recipes like vegan, healthy-oil, high-protein and so on. This issue was requested by Suzan Hoca.

### Pull Requests
- PR [#674](https://github.com/bounswe/bounswe2025group6/pull/674): Added necessary diet tag, this pr wasn't so easy to implement as it sounds, since we misfigured our table designs in 352. We needed to make some join operations and we have also a special case for vegan and gluten-free tahs, where we need to check if each recipe ingredient have that tags, in the other tags such as high protein, we were accepting if only one has the tag.

### Code Reviews
- PR [#670](https://github.com/bounswe/bounswe2025group6/pull/670): Özgür's user created objects endpoints. We now can return user_id-> recipes, user_id->comments and so on, so the frontend can use for better efficency.
- PR [#681](https://github.com/bounswe/bounswe2025group6/pull/681): Özgür's activtiy stream pr that returns many info about the user whose id is given, such as shared recipes, follows who and so on. We now show them on the main dashboard.
- PR [#703](https://github.com/bounswe/bounswe2025group6/pull/703): Özgür's update for reportable content types, now also qa question and answers can be reported.

### Other Contributions
- Prepared for milestone 3 demo that we will present with Talha, created the scenerio flow before the Demo presentation and met with Talha for smoother handover in the Demo.
## 📝 Work Completed This Week

### Issues Created

- Issue [#489](https://github.com/bounswe/bounswe2025group6/issues/489): Fix a bug that is noticed in the previous weeks.
- Issue [#516](https://github.com/bounswe/bounswe2025group6/issues/516): Add recipes and ingredients unit tests to fully cover all the aspects of the backend testing.
- Issue [#520](https://github.com/bounswe/bounswe2025group6/issues/520): Create Weekly Efforts Week 7, and check if everyone submitted their effort.
- Issue [#532](https://github.com/bounswe/bounswe2025group6/issues/532): Analytics endpoint soft delete debug.

### Pull Requests
- PR [#504](https://github.com/bounswe/bounswe2025group6/pull/504): Small fix regarding a miss merged PR, now merged to main branch correctly.
- PR [#519](https://github.com/bounswe/bounswe2025group6/pull/519): Now we fully cover all the features and functionalities in both recipes and ingredients models. Remember we have added some fields such as dietary info for ingredients (carbs, fat, protein, calories) and also cost calculation for recipes (for each of the four markets). Since ingredients have diet info recipes were fetching them. But we didn't write any tests regarding all these functionalities. This pr covers all the untested functionalites in both recipes and ingredients app, thereby bringing backend unit test coverage up to almost 100%.
- PR [#521](https://github.com/bounswe/bounswe2025group6/pull/521): Fix cost per serving logic. Now fetches user preffered currency.
- PR [#533](https://github.com/bounswe/bounswe2025group6/pull/533): Analytics endpoint was keeping track of objects from db but we're using soft delete, now tracks soft deleted objects.

### Code Reviews
- PR [#518](https://github.com/bounswe/bounswe2025group6/pull/518): Özgür added unit tests for the parts he developed, making 100% unit test coverage together with my development, also added an endpoint to get number of recipes to calculate their badge status.
- PR [#536](https://github.com/bounswe/bounswe2025group6/pull/536): Özgür's add unbookmark endpoint and fix login security


### Other Contributions
- Reviewed many uncompleted issues and reminded those tasks to assignees and reviewers.
- Discussed the second milestone roadmap and tasks to do up to next week. We had decided that every development will be finished one week before the second milestone and communicated with the team if something lacks.
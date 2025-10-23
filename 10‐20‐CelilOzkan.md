## 📝 Work Completed This Week

### Issues Created
- Issue [#419](https://github.com/bounswe/bounswe2025group6/issues/419): Finalized implementation of one of the most complex tasks in backend. The task includes fetching user currency preference and giving ingredient and recipes in meaningful pricing for 4 of the well known markets. I also update sqls to populate some DB data.
- Issue [#420](https://github.com/bounswe/bounswe2025group6/issues/420): Implemented necessary endpoints for the mealplanner page.
- Issue [#480](https://github.com/bounswe/bounswe2025group6/issues/480): Contributed to weekly efforts issue.
- Issue [#389](https://github.com/bounswe/bounswe2025group6/issues/389): Prepared (with talha) general structure of the milestone 1 report.
- Issue [#481](https://github.com/bounswe/bounswe2025group6/issues/481): Deeply analyzed milestone 1 mistakes and introduced a roadmap and task distribution for milestone 2. Also places some new restrictions to ensure last minute task handling.
- Issue [#481](https://github.com/bounswe/bounswe2025group6/issues/483): Ingredients nutrion info update
- Issue [#489](https://github.com/bounswe/bounswe2025group6/issues/489): Fix a bug related to cost per serving is always calculated in the currency that was used as preferredCurrency when the recipe is created.

### Pull Requests
- PR [#471](https://github.com/bounswe/bounswe2025group6/pull/471): A fix to remove user rate limit quotes.
- PR [#482](https://github.com/bounswe/bounswe2025group6/pull/482): One of the most detailed prs in our repo. It introduces some standarts for our ingredinets. Make them all have some base quantity and base unit, only some of the units can be convertable, and many more constraints. With this pr we're able to dynamically fetch a price of a recipe from its added ingrediets. We also fetch and give prices in usd or try based on user's currency preference in his profile.
- PR [#485](https://github.com/bounswe/bounswe2025group6/pull/485): A continuation to previous PR [#482](https://github.com/bounswe/bounswe2025group6/pull/482). Now we can also dynamically fetch carbs, protein, fat and calories info from ingredients and put those info in recipes page. 
- PR [#488](https://github.com/bounswe/bounswe2025group6/pull/488): Meal planner endpoint is implemented for frontend to enable them fetch recipes with almost all fields as parameter option.

### Code Reviews
- PR [#475](https://github.com/bounswe/bounswe2025group6/pull/475): A hotfix for steps field parsing in recipes page.

### Other Contributions
- Reviewed many uncompleted issues and reminded those tasks to assignees and reviewers.
- Planned the second milestone roadmap and tasks to do. Discussed weak points at our first milestone demo. 
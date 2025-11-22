## 📝 Work Completed This Week

### Issues Created
- Issue [#573](https://github.com/bounswe/bounswe2025group6/issues/573): Meal planner was returning recipe costs only in USD because it wasn’t using the user’s preferred currency. Updated the endpoint to access user context so it can return USD or TRY dynamically, consistent with other recipe endpoints.
- Issue [#586](https://github.com/bounswe/bounswe2025group6/issues/586): Needed a clean and consistent dataset for Milestone 2. Prepared a diverse example dataset and also generated mock data specifically for the milestone demo.
- Issue [#589](https://github.com/bounswe/bounswe2025group6/issues/589): Meal planner lacked the ability to exclude allergens. Added the missing allergens filter so recipes containing selected allergens are removed from the results.
- Issue [#591](https://github.com/bounswe/bounswe2025group6/issues/591): Nutrition filters failed because recipe nutrition fields weren’t populated directly. Implemented logic to fill nutrition fields during recipe creation, enabling correct filtering in the meal planner.
- Issue [#598](https://github.com/bounswe/bounswe2025group6/issues/598): Added the issue to create weekly effort documentation for each team member.
- Issue [#599](https://github.com/bounswe/bounswe2025group6/issues/599): Although previosuly I solved a bug regarding that topic, I had only fixed the logic that was not saving anything into db and reading prices from each recipes' ingredients. However even after that fix, we discovered that we saved TRY prices and USD prices as just numbers into db column named cost_per_serving, hence later filtering logic was buggy, since it assumes all in USD. This issue fixed that, and saves anything into DB in USD, gives any information from backend to frontend in prefered currency.

### Pull Requests
- PR [#580](https://github.com/bounswe/bounswe2025group6/pull/580): Meal planner always returned USD prices due to missing user context. Updated the endpoint to access the user's preferred currency, enabling correct USD/TRY cost retrieval.
- PR [#590](https://github.com/bounswe/bounswe2025group6/pull/590): Meal planner was missing an allergen exclusion option. Added the allergens filter so recipes containing specified allergens are removed.
- PR [#595](https://github.com/bounswe/bounswe2025group6/pull/595): Nutrition filtering on the meal planner didn’t work because recipe nutrition fields weren’t populated. Implemented logic to fill these fields during recipe creation so meal planner filters operate correctly.
- PR [#600](https://github.com/bounswe/bounswe2025group6/pull/600): As details explained above, we save into DB anything in USD, and show anything in prefered currency.

### Code Reviews
- PR [#566](https://github.com/bounswe/bounswe2025group6/pull/566): Ingredient base unit, price, and nutrition display fixes on the frontend. Verified calculations, currency handling, and display logic; changes were straightforward and functioned properly during review.
- PR [#568](https://github.com/bounswe/bounswe2025group6/pull/568): Backend/DB and frontend adjustments such as fixing ingredient search, updating pagination size, and correcting allergen info in the SQL dataset. Checked logic and dataset updates for correctness and approved.
- PR [#579](https://github.com/bounswe/bounswe2025group6/pull/579): Smaller UI and consistency fixes including allergen field mismatch handling, filter button styling updates, and standardized button components. Reviewed quickly for correctness and visual consistency, everything aligned as expected.
- PR [#583](https://github.com/bounswe/bounswe2025group6/pull/583): Another broad frontend update introducing bookmarking, following, roles/badges, ingredient translations, service refactors, and major UI restyling. Reviewed with a focus on verifying workflow consistency and page responsiveness; due to its scope, performed practical checks rather than deep modular analysis and approved after confirming stable behavior.
- PR [#593](https://github.com/bounswe/bounswe2025group6/pull/593): A very large frontend bug-fix and UI improvement package covering profile fields, formatting, component sizing, filters, ingredient dropdown issues, role badges, translation features, and multiple UI modernizations. Since it touched many areas and we were under time pressure, the review focused on checking core functionality, confirming that major regressions were avoided, and ensuring the changes behaved as intended before approving.
- PR [#602](https://github.com/bounswe/bounswe2025group6/pull/602): Changes regarding the create and delete buttons positions on meal planner page and their colors. Also changed from frontend dynamic fetching to static sending requests to backend
- PR [#604](https://github.com/bounswe/bounswe2025group6/pull/604): Selcuks UI updates for prettier formats.
- PR [#606](https://github.com/bounswe/bounswe2025group6/pull/606): Enhancing already developed unit tests, and also introduing integration test by Özgür.
- PR [#612](https://github.com/bounswe/bounswe2025group6/pull/612): Fix regarding the issue of showing user and its id, and not showing username, due to misfetching of frontend. Handled by Selçuk.

### Other Contributions
- Final preps for the milestone 2. Fixing bugs. Ensuring task completions. Communication btw teams.
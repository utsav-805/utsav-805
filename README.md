# Hi, I'm Utsav 👋

I build test automation and the CI pipelines that run it, mostly with **Playwright**, **TypeScript** and **GitHub Actions**. I also build small machine learning projects in Python.

## Open source: [Nudgebee](https://github.com/nudgebee/nudgebee)

Nudgebee is an open-source agentic operations platform for cloud, SRE and DevOps teams. I work on its end-to-end tests:

- **Got the open-source build under test.** Added an environment and a scheduled CI run so the Playwright suite tests the hosted app the way users see it. ([#602](https://github.com/nudgebee/nudgebee/pull/602))
- **Made the nightly run finish.** It was hitting a 3-hour limit with 364 tests still unrun. I scoped it to the 717 tests that apply to the open-source build and grouped its Slack alerts by run. ([#995](https://github.com/nudgebee/nudgebee/pull/995))
- **Found checks that passed without testing anything.** Fixed a broken sign-in and the pull request checks that went green with zero tests run. ([#691](https://github.com/nudgebee/nudgebee/pull/691))
- **Tracked down a flaky test.** A late page response was emptying a table in the middle of a test. ([#1003](https://github.com/nudgebee/nudgebee/pull/1003))

[See all my merged pull requests →](https://github.com/nudgebee/nudgebee/pulls?q=is%3Apr+author%3Autsav-805+is%3Amerged)

## Projects

- **[Car Price Prediction](https://github.com/utsav-805/Car-Price-Prediction)**: a Flask web app that estimates a used car's price with a random forest model (R² of 0.91 on held-out data).
- **[Credit Card Fraud Detection](https://github.com/utsav-805/Credit-Card-Fraud-Detection-using-Machine-Learning-)**: a Flask web app that flags fraudulent card transactions. On held-out data it caught 72 of 95 frauds with 6 false alarms.

## Tools I use

**Testing and CI:** Playwright, TypeScript, GitHub Actions<br>
**Python:** Flask, scikit-learn, pandas, Jupyter

Branch Workflows
===

Our workflow consists of five types of branches, each with different roles:

| BRANCH      | EXAMPLE                     | ROLE                                                |
|:------------|:----------------------------|:----------------------------------------------------|
| `develop`   | -                           | Integration Branch before Merging into `main`       |
| `main`      | -                           | Production Ready Code                               |
| `fix/*`     | `fix/123-broken-form`       | Based on latest `develop` and GitHub Issue Specific |
| `feature/*` | `feature/123-mobile-header` | Based on latest `develop` and Feature Specific      |
| `release/*` | `release/v1.2.3`            | Based on latest `develop` and Release Specific      |
| `hotfix/*`  | `hotfix/mobile-menu`        | Based on latest `main` and Hotfix Specific          |

Here is an example of how code flows through this repository:

![Gitflow Workflow](https://manifestinteractive-github.s3.us-east-1.amazonaws.com/dev-workflow.png)

Creating New Branches
===

We use the following naming conventions for creating and managing branches.  During normal development, you should be using `fix/*` and `feature/*` branches.  You do not need need to make developer name specific branches for potential Pull Requests, e.g. `jane/123-footer` or `dev/john/234-header` as we will want to be able to move tickets between developers as needed, and making developer specific branch names will be confusing.  If we need to know who worked on a branch, we can always view the commit history.  You can also use tools in VS Code such as **[GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)** for this purpose.

Fix
---

> Each Bug Fix reported on GitHub should have its own `fix/*` branch.  The branch name should be formatted `fix/###-issue-name` where `###` is the GitHub Issue Number, and `issue-name` is a 1-3 word summary of the issue.

1. Checkout latest `develop` branch
2. Pull down the latest changes via `git pull`
3. Create a new branch with the structure `fix/*`, e.g. `fix/123-broken-form`
4. When you are ready to submit your code, submit a new Pull Request that merges your code into `develop`
5. Tag your new Pull Request with `Ready for Code Review`

Feature
---

> Each New Feature should reside in its own `feature/` branch. The branch name should be formatted `feature/###-feature-name` where `###` is the GitHub Issue Number, and `feature-name` is a 1-3 word summary of the feature.

1. Checkout latest `develop` branch
2. Pull down the latest changes via `git pull`
3. Create a new branch with the structure `feature/*`, e.g. `feature/123-mobile-header`
4. When you are ready to submit your code, submit a new Pull Request that merges your code into `develop`
5. Tag your new Pull Request with `Ready for Code Review`

Release
---

> Each New Release should reside in its own `release/` branch.  The branch name should be formatted `release/v#.#.#` where `v#.#.#` is the next version number to be deployed. Our version numbers use [Semantic Versioning](https://semver.org/), e.g. MAJOR.MINOR.PATCH.

**NOTE:**  New Release Branches should only be created by the Release Manager.

1. Checkout latest `develop` branch
2. Pull down the latest changes via `git pull`
3. Create a new branch with the structure `release/*`, e.g. `release/v1.2.3`
4. When you are ready to submit your code, submit a new Pull Request that merges your code into `main`
5. Tag your new Pull Request with `Ready for Code Review`

Hotfix
---

> Emergency Hotfixes should reside in their own `hotfix/` branch.  The branch name should be formatted `hotfix/hotfix-name` where `hotfix-name` is a 1-3 word summary of the new hotfix.

**NOTE:**  New Hotfix Branches should only be created by the Release Manager.

1. Checkout latest `main` branch
2. Pull down the latest changes via `git pull`
3. Create a new branch with the structure `hotfix/*`, e.g. `hotfix/mobile-menu`
4. When you are ready to submit your code, submit a new Pull Request that merges your code into `main`
5. Tag your new Pull Request with `Ready for Code Review`

Continuous Integration
===

We have three Environments, each set up with Continuous Integration and independent URLs for testing.

| ENVIRONMENT | TAG | BRANCH | SOURCE BRANCH |
|:------------|:----|:-------|:-----|
|[![Production Environment](https://img.shields.io/badge/ENV-Production-red.svg?style=for-the-badge&logo=digitalocean&logoColor=ffffff&logoWidth=16)](https://manifestinteractive.com)|`vx.x.x`|-|`main`|
|[![Staging Environment](https://img.shields.io/badge/ENV-Staging-blue.svg?style=for-the-badge&logo=digitalocean&logoColor=ffffff&logoWidth=16)](https://staging.manifestinteractive.com)| `staging-*`|-|`release/*` or `hotfix/*`
|[![Development Environment](https://img.shields.io/badge/ENV-Development-green.svg?style=for-the-badge&logo=digitalocean&logoColor=ffffff&logoWidth=16)](https://dev.manifestinteractive.com)|-|`develop`|`develop`|

- [X] **Production** is deployed when a Tagged Branch matching `vx.x.x` is created from `main`
- [X] **Staging** is deployed when a Tagged Branch matching `staging-*` is created from a `release/*` or `hotfix/*` branch
- [X] **Development** is deployed with any Pull Request that is merged into the `develop` branch
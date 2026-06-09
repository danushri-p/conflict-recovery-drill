# What Was Broken

The repository contained several workflow issues that made the release process risky. Commit `0d42bc3` added recovery reports and validation test files directly into the main branch without going through a proper review process. The commit history also showed multiple overlapping feature integrations involving tax calculation and discount logic. This created confusion regarding which implementation represented the stable version of the application.

Additionally, the repository history contained several feature-related commits such as `3f1514d` (5% tax calculation), `fea73ef` (10% global discount), and `6f3eb9b` (discount integration with rounding fixes). Without proper documentation and branch synchronization, these changes increased the risk of releasing incorrect payment calculations.

# Recovery Actions Taken

I first inspected the repository using `git log --oneline --all --graph --decorate` to understand the commit history and identify problematic changes. Next, I verified the available branches using `git branch -a` and checked the repository status using `git status`.

To ensure recovery work did not affect the main branch directly, I created and worked from a dedicated branch named `recovery/main-fix`. After reviewing the commit history, I used `git revert 0d42bc3` to safely undo the commit that added recovery documentation and validation files. I selected `git revert` instead of `git reset` because revert preserves commit history and is the safer option when working with commits that may already exist on a shared branch.

After completing the revert, I verified the repository state using `git log --oneline --graph` and `git status`, then pushed the recovery branch to GitHub using `git push origin recovery/main-fix`.

# Conflict Resolution Decisions

The repository contained multiple payment-related changes involving tax calculations and discount logic. I reviewed the commits responsible for these features and ensured that the stable release version retained the required functionality.

The tax calculation implementation introduced by commit `3f1514d` and the discount-related changes introduced by commits `fea73ef` and `6f3eb9b` were analyzed to confirm that payment calculations remained accurate. The objective was to preserve valid business logic while removing unnecessary or unsafe changes from the release path.

# Repository State After Recovery

Following the recovery process, the repository history became cleaner and easier to understand. The unnecessary documentation and test additions were reverted safely, the recovery work remained isolated in the `recovery/main-fix` branch, and the working tree was left in a clean state.

The repository is now ready for code review through a pull request before merging into the main branch. The recovery branch provides a documented and auditable recovery process that preserves project history while reducing deployment risk.

# Repository Branch Protection Rules
This page documents the current branch protection rules enforced on the primary branches of this repository to maintain stability, quality, and security.
## Applied Branches
* `main`
* `release/*` (all branches matching this pattern)
## Mandatory Rules
The following rules are mandatory for all protected branches:
### 1. Require a Pull Request (PR) before merging
* **Enforced:** Merging requires an approved Pull Request.
* **Purpose:** Ensures code review by at least one other team member.
### 2. Require Status Checks to pass before merging
* **Checks Required:**
    * CI/CD Build Check (e.g., Jenkins/GitHub Actions)
    * Static Analysis (e.g., Linters, Security Scanners)
* **Purpose:** Prevents merging code that fails automated testing or quality checks.
### 3. Require one Code Owner Review
* **Enforced:** At least one review from an assigned Code Owner must be approved.
* **Purpose:** Guarantees that key feature areas are reviewed by the domain experts.
### 4. Require signed commits
* **Enforced:** All commits must be signed with a GPG key.
* **Purpose:** Verifies the authorship of commits for enhanced security and non-repudiation.
## Administrative Exceptions
* Administrators and repository maintainers are the only users permitted to bypass these rules in **critical emergency situations only**. All emergency bypasses **must** be documented in the relevant issue/PR thread immediately afterward.
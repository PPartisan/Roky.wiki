To maintain high standards and keep our codebase clean and manageable, we follow specific guidelines for contributions. These guidelines cover our **branching model**, **commit messages**, and **code quality practices**.

## Branching Model

We use [Git Flow](https://www.gitkraken.com/learn/git/git-flow) to manage our branches and development process. This model ensures a stable main branch while allowing for active development on new features and bug fixes.

### Branch Naming Conventions

Please adhere to the following branch naming conventions when creating branches:

For main/release branches (e.g., hotfixes):

```shell
hotfix/(issue_number)_some-text
```
For development branches targeting `develop` (e.g., new features or bug fixes):

```shell
bugfix/(issue_number)_some-text
feature/(issue_number)_some-text
```
Replace `(issue_number)` with the GitHub issue number associated with the task. This structure makes tracking contributions and aligning them with project issues easy.

## Commit Messages

Clear, descriptive commit messages make it easier for everyone to understand the changes and review code efficiently. Please use the following format:

```
#<issue_number>: <type> <description>
```
* **Issue number:** Reference the GitHub issue number. Adding the `#` helps link the commit to the ticket making it easier to track the motivation behind the changes.
* **Type:** Optionally specify a general type for your commit. For ideas, see [Conventional Commits](https://www.conventionalcommits.org/).
* **Description:** Provide a concise, meaningful summary of the changes.

### Example

```bash
#42: fix corrected username validation
```
## Code Quality and Standards

To maintain consistency and reliability in Roky, all code contributions should adhere to our quality standards:

- **Follow Project Formatting**: Ensure your code is well-formatted, readable, and consistent with the existing codebase.
- **Write Tests**: Use **JUnit5**, **Kotest**, and **MockK** to add or update unit tests as needed. All new features and bug fixes should have adequate test coverage.
- **Run CI Checks**: All commits are subject to continuous integration (CI) checks. These checks validate code quality, adherence to standards, and functionality, helping us catch issues before they merge into the main branch. You can run these locally by running the `test` or `build` gradle tasks.

## Submitting a Pull Request (PR)

To submit a contribution, create a pull request (PR) with the following steps:

1. **Sync with the target branch (often `develop`)**: Make sure your branch is up-to-date with the latest changes in the target branch.
2. **Review Your Code**: Check for formatting, logic errors, and code quality before opening a PR. Please make sure all unit tests pass.
3. **Open a PR**: When ready, open a pull request targeting the appropriate branch. Provide a summary of your changes and any necessary context for reviewers.
4. **Respond to Feedback**: Be prepared to adjust if feedback is provided during the PR review. This helps maintain code standards.

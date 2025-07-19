📚 Table of Contents

1. [Create an Issue](https://github.com/CynicDog/agile-github-starter/wiki/_new#create-an-issue)
2. [Commit Code to the Branch](https://github.com/CynicDog/agile-github-starter/wiki/_new#commit-code-to-the-branch)
3. [Open a Pull Request](https://github.com/CynicDog/agile-github-starter/wiki/_new#open-a-pull-request)
4. [CI/CD Bot Comment](https://github.com/CynicDog/agile-github-starter/wiki/_new#cicd-bot-comment)
5. [Merge Sequence](https://github.com/CynicDog/agile-github-starter/wiki/_new#merge-sequence)
6. [Production Deployment](https://github.com/CynicDog/agile-github-starter/wiki/_new#production-deployment)
7. [Cleanup](https://github.com/CynicDog/agile-github-starter/wiki/_new#cleanup)

### How It Works — Step-by-Step

1. ### Create an Issue

   * Start by creating a new GitHub issue
     <img alt="image" src="https://github.com/user-attachments/assets/c46e6aa3-7e50-4efb-9a98-9e44d86fc1bb" />

   * This will automatically create a new branch:

     * `feature/issue-<number>` — for regular work
     * `hotfix/issue-<number>` — if the issue is labeled `hotfix`
     <img alt="image" src="https://github.com/user-attachments/assets/9c0ee94d-7db2-4b38-b9e9-e1918d8d9e4f" />




2. ### Commit Code to the Branch

   * Checkout the branch locally:

     ```bash
     git checkout feature/issue-42
     ```
   * Make your changes and push commits as usual.

3. ### Open a Pull Request

   * Open a PR from your feature branch to the `main` branch 
   <img alt="image" src="https://github.com/user-attachments/assets/857a5ef6-52df-464c-a2af-b94c2c6c56a1" />


4. ### CI/CD Bot Comment

   * When you open a PR to `main`, the bot will post a checklist comment:
   <img width="900" alt="image" src="https://github.com/user-attachments/assets/497a1bc1-c699-4895-84e3-5c3a80ca02c6" />

   * Each comment triggers the corresponding GitHub Actions workflow.
   <img alt="image" src="https://github.com/user-attachments/assets/178a546f-776a-4ed1-a244-10766b8173b7" />

   * Monitor the CI/CD workflow runs at GitHub Actions tab for the repository.
   <img alt="image" src="https://github.com/user-attachments/assets/1d5ca2a8-e7f0-4cd6-85d5-ebc6b5ecd76b" />


5. ### Merge Sequence

   * Merge your PR to:

     * `development` — after passing build & deploy checks
     * `stage` — for pre-prod validation
     * `main` — for final production release

6. ### Production Deployment

   * For **feature branches**:

     * Use the build artifact from the `stage` branch 
     * Trigger `deploy for production` via comment
     * Then merge the PR to `main`

   * For **hotfix branches**:

     * Merging the PR to `main` will **automatically deploy**
     * The hotfix branch will be deleted, which triggers the deployment

7. ### Cleanup

   * The original GitHub issue will automatically close once its branch is deleted.

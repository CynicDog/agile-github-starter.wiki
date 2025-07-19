# agile-github-starter

A GitHub template for Agile teams, automating CI/CD pipelines and simplifying multi-environment deployments through PR-driven workflows.

Designed to integrate testing, environment-specific deployments, and team collaboration via **Pull Request comments**.

## GitHub Flow Chart 
<img alt="image" src="https://github.com/user-attachments/assets/5e3ad8b3-bf30-4424-9834-8a7a464e0797" />

## 🚀 Key Features

- **Environment-Specific CI/CD Pipelines**  
  Isolated workflows for development, staging, and production.

- **Automated Testing**  
  Runs tests on each PR before offering deployment steps.

- **Comment-Driven Workflow Triggers**  
  Trigger CI/CD flows by commenting on the PR – no manual dispatches or UI clicks.

- **Progressive Promotion Model**  
  Code is promoted through `development → stage → main` via defined steps.

- **Hotfix Automation**  
  Automatically triggers production deployment and closes linked issues when hotfix branches (`hotfix/issue-*`) are deleted, streamlining urgent fixes and cleanup.

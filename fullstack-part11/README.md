# Full Stack Open CI/CD

This repository contains the Pokedex application and CI/CD exercises completed as part of Part 11 of the Full Stack Open course by the University of Helsinki.

## Repository

GitHub repository:

https://github.com/harshaa003/fullstack-part11

## Project Overview

The project focuses on implementing Continuous Integration and Continuous Deployment (CI/CD) practices using GitHub Actions.

It includes automated testing, code quality checks, build processes, deployment workflows, and other CI/CD concepts.

## Commands

Install dependencies:

```bash
npm install
```

Available commands:

- `npm start` – Run the webpack development server.
- `npm test` – Run the Jest test suite.
- `npm run test:e2e` – Run Playwright end-to-end tests.
- `npm run eslint` – Run ESLint.
- `npm run build` – Create a production build.
- `npm run start-prod` – Serve the production build.

## Testing

The project uses automated testing and code quality checks, including:

- ESLint
- Jest
- Playwright
- Production build verification

## GitHub Actions

GitHub Actions workflow files are located in:

`.github/workflows/`

The workflows cover CI/CD automation, testing, linting, deployment, release tagging, notifications, and periodic health checks.

## Periodic Health Check

The periodic health-check workflow is located at:

`.github/workflows/period.yml`

It checks the availability of the deployed application and supports manual triggering through `workflow_dispatch`.

## Topics Covered

- GitHub Actions
- Continuous Integration
- Continuous Deployment
- Automated testing
- ESLint
- Jest
- Playwright
- Deployment automation
- Workflow dependencies
- Release tagging
- Success and failure notifications
- Periodic health checks
- Pull request workflows
- Repository protection

## Full Stack Open

This project is part of the Full Stack Open course by the University of Helsinki.

Course: https://fullstackopen.com/

## Attribution

Original project attribution and applicable license information are retained in accordance with the source repository.

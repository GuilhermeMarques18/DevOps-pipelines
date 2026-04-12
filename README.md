# DevOps Pipeline 

A study project focused on introducing and practicing **CI/CD** using **GitHub Actions** and **Node.js**.

## About the Project

This repository contains a minimal Node.js application created to simulate the execution of scripts and automated tests. The main goal is to demonstrate how a Continuous Integration (CI) pipeline works in practice whenever new code is pushed to the repository.

## 🛠️ Technologies Used

- **Node.js:** Runtime environment for executing scripts and simulating tests.
- **NPM:** Package manager and script runner.
- **GitHub Actions:** Workflow automation for CI/CD.

## 🚀 How to Run Locally

Make sure you have Node.js installed on your machine.

### 1. Clone the repository
```bash
git clone https://github.com/GuilhermeMarques18/DevOps-pipelines.git
cd DevOps-pipelines
```

### 2. Run the application
```bash
npm start
```

### 3.Run the tests
To execute the test simulation configured in the project, run:
```bash
npm test
```

⚙️ Continuous Integration (CI)

This project includes a GitHub Actions workflow.
On every push to the main branch, the CI pipeline is automatically triggered to set up the Node.js environment and run the tests (npm test), ensuring continuous code integrity.

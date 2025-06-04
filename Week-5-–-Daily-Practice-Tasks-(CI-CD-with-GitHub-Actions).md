## Week 5 – Daily Practice Tasks (CI/CD with GitHub Actions) 

### Task 1 – Introduction to GitHub Actions 

* GitHub Action:

   A GitHub Action is a reusable unit of work that performs a specific task in a workflow.
   For example, an action can:

   - Check out your repository code.

   - Set up a specific programming environment.

   - Run a test suite.

   - Deploy an application.

   - Actions are like building blocks you can combine to create automated workflows.

* The difference between a job and a step:

| **Concept** | **Description**                                                                                                                                                                                                         |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Job**     | A **job** is a collection of **steps** that run on the same virtual machine (runner). Jobs are independent by default and can run in parallel, unless configured to depend on others. Each job has its own environment. |
| **Step**    | A **step** is a single task or command within a job. Steps run sequentially within the same job. They can either run an action (e.g., checkout code) or a custom command (e.g., `npm install`).                         |

* triggers a workflow:

   A workflow is triggered by events. <br />
   These are specific activities in your repository or external systems that start the workflow. <br />
   Common triggers include: <br />

     - Push to a branch.
     - Pull request opened, synchronized, or closed.
     - Issue created or labeled.
     - Scheduled time (e.g., daily at midnight using cron).
     - Manual dispatch (on demand).

     You define these triggers in your workflow YAML file under the on keyword.

    Example:
    
    ```
    on:
     push:
       branches:
          - main
     pull_request:
    ```


### Task 2 – Basic CI Pipeline for Testing 

1. In the project’s root, creating a new folder .github/workflows.
2. Inside .github/workflows, create a file named ci.yml.
3. A template for a Node.js app:

```
name: CI Pipeline

on:
  push:
    branches:
      - "**"
    paths:
      - 'backend/**'
  pull_request:
    branches:
      - "**"
    paths:
      - 'backend/**'

jobs:
  build-and-test:
    runs-on: ubuntu-latest


    steps:
    - name: Checkout Repository
      uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'

    - name: Check Node.js Version
      run: node --version

    - name: Install Dependencies
      working-directory: backend
      run: npm install

    - name: Run Tests
      working-directory: backend
      run: npm test

```


### Task 3 – Matrix Strategy

```
strategy:
      matrix:
        node-version: [18, 20]

- name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
```


### Task 4 – Matrix Strategy

```
    - name: Run Tests
      working-directory: backend
      run: npm test > test-report.txt

    - name: Upload Test Report Artifact
      uses: actions/upload-artifact@v3
      with:
        name: test-report-${{ matrix.node-version }}
        path: backend/test-report.txt

    - name: Start App on Port 3000
      working-directory: backend
      run: |
        npm start &
        echo "Waiting for server..."
        sleep 5

    - name: Check Service Availability (localhost:3000)
      run: |
        curl --fail http://localhost:3000 || echo "Service check failed on localhost:3000"
```


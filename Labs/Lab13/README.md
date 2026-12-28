# Lab 13: Jenkins Pipeline as Code (Maven Builds, Parameters and Groovy Scripts)

**Student:** Kiran Siddique
**Registration No.:** 2023-BCS-052
**Section:** A
**GitHub Username:** KiranSiddique
**Jenkins Login (Ubuntu user):** kiransiddique
**Server:** Ubuntu server, IP 192.168.232.131, Jenkins 2.580.3
**Course:** DevOps (CS-649 Cloud DevOps), Instructor Sir Waqas Saleem
**Submission Path:** `DevOps/Labs/Lab13`
**Date:** 28 December 2026

---

## 1. Lab Summary

In this lab I created a Jenkins Pipeline job named `my-pipeline` and loaded the Hello World sample with the Groovy Sandbox enabled. I then pointed the job at a Jenkinsfile on the `jenkins-jobs` branch of my fork of the Java Maven starter application (`https://github.com/KiranSiddique/java-maven-app.git`).

I built the pipeline step by step:

1. Read the pipeline from Git and observed the missing-Jenkinsfile failure.
2. Added post actions and compared success and failure behaviour.
3. Used environment variables in `when` expressions to skip stages.
4. Set a version in the `environment` block and compared two credential bindings.
5. Configured a Jenkins Maven tool and ran `mvn package`.
6. Defined build parameters that control the Test stage and print values in Deploy.
7. Moved the stage functions into `script.groovy` and loaded them with `load`.

**Status:** 18 of 19 required screenshots captured. Task 7 is in progress: the Groovy script is loaded and the final console screenshot and the deployment input prompt are still to be completed.

---

## 2. Folder Structure

```
DevOps/
└── Labs/
    └── Lab13/
        ├── README.md                       (this file)
        ├── Lab13_Solution.pdf              (solution report with captions)
        ├── assets/                         (lab examples)
        └── screenshots/
            ├── task1_pipeline_script_sandbox.png
            ├── task1_pipeline_scm_config.png
            ├── task1_missing_jenkinsfile.png
            ├── task1_jenkinsfile_on_github.png
            ├── task1_pipeline_success.png
            ├── task2_post_success.png
            ├── task2_post_failure.png
            ├── task3_test_branch_condition.png
            ├── task3_build_even.png
            ├── task3_build_odd.png
            ├── task4_version_console.png
            ├── task4_environment_credentials_console.png
            ├── task4_with_credentials_console.png
            ├── task5_maven_tool_config.png
            ├── task5_maven_package_console.png
            ├── task6_build_parameters.png
            ├── task6_tests_enabled_console.png
            ├── task6_tests_skipped_console.png
            └── task7_groovy_pipeline_console.png     (pending)
```

---

## 3. Environment Setup

| Item | Value |
|---|---|
| Jenkins URL | http://192.168.232.131:8000 |
| Pipeline job | `my-pipeline` (Pipeline type) |
| Definition | Pipeline script from SCM, SCM: Git |
| Repository | https://github.com/KiranSiddique/java-maven-app.git (fork) |
| Branch specifier | `*/jenkins-jobs` |
| Script path | `Jenkinsfile` |
| Maven tool | `Maven`, Install automatically, version 3.9.10 |
| Practice credential | `Dockerhub-Credentials` (Username with password, dummy values, Global scope) |
| Build parameters | `ENVIRONMENT` (string, default `1.1.0`), `VERSION` (choice `1.1.0`, `1.2.0`, `1.3.0`), `EXEC_TESTS` (boolean, default `true`) |

SSH connection used for all terminal evidence:

```powershell
ssh kiransiddique@192.168.232.131
```

---

## 4. Task-by-Task Walkthrough

### Task 1: Create a Pipeline from Git

**Step 1.1: Hello World job.** Created `my-pipeline` from New Item, chose Pipeline, set the definition to Pipeline script, loaded the Hello World sample and checked **Use Groovy Sandbox**.
*Screenshot:* `task1_pipeline_script_sandbox.png`

**Step 1.2: Fork the repository.** Forked `WaqasSaleem47/java-maven-app` into my account. I unchecked **Copy the main branch only** so that `jenkins-jobs` was included. I confirmed that `jenkins-jobs` had no `Jenkinsfile` at the root.

**Step 1.3: Configure Git.** In `my-pipeline` → Configure → Pipeline:

| Setting | Value |
|---|---|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `https://github.com/KiranSiddique/java-maven-app.git` |
| Credentials | none (public repository) |
| Branch Specifier | `*/jenkins-jobs` |
| Script Path | `Jenkinsfile` |

*Screenshot:* `task1_pipeline_scm_config.png`

**Step 1.4: Observe the missing file.** Build Now failed with `ERROR: Unable to find Jenkinsfile` and `Finished: FAILURE`. This shows that Jenkins looks for the file at the root of the branch.
*Screenshot:* `task1_missing_jenkinsfile.png`

**Step 1.5: Commit the Jenkinsfile.** Added a `Jenkinsfile` at the root of `jenkins-jobs`:

```groovy
pipeline {
  agent any
  stages {
    stage('Build') {
      steps { echo 'building the application...' }
    }
    stage('Test') {
      steps { echo 'testing the application...' }
    }
    stage('Deploy') {
      steps { echo 'deploying the application...' }
    }
  }
}
```

*Screenshot:* `task1_jenkinsfile_on_github.png`

**Step 1.6: Successful run.** Build Now completed Checkout SCM, Build, Test and Deploy, ending with `Finished: SUCCESS`.
*Screenshot:* `task1_pipeline_success.png`

---

### Task 2: Post Actions on Success and Failure

**Step 2.1: Success.** Added a `post` block after `stages`:

```groovy
post {
  always { echo 'Pipeline finished' }
  success { echo 'Pipeline succeeded' }
  failure { echo 'Pipeline failed' }
}
```

*Screenshot:* `task2_post_success.png` (`always` and `success` ran)

**Step 2.2: Failure.** Added `error("Forcing failure in test stage")` to the Test stage. Deploy was skipped, the `always` and `failure` conditions ran, and the build ended with `FAILURE`.
*Screenshot:* `task2_post_failure.png`

---

### Task 3: Run Stages Conditionally

**Step 3.1: Environment variables.** Opened `http://192.168.232.131:8000/env-vars.html` and noted `BUILD_NUMBER`. `BRANCH_NAME` is only set in Multibranch Pipeline jobs, so it is empty in this regular Pipeline job.

**Step 3.2: Branch condition.** Removed the temporary error line and added this to the Test stage:

```groovy
stage('Test') {
  when { expression { env.BRANCH_NAME == 'dev' } }
  steps { echo 'testing the application...' }
}
```

Test was skipped because the condition was false.
*Screenshot:* `task3_test_branch_condition.png`

**Step 3.3: Even and odd build numbers.** Replaced the Test condition with a condition on the Build stage:

```groovy
stage('Build') {
  when { expression { env.BUILD_NUMBER.toInteger() % 2 == 0 } }
  steps { echo 'building the application...' }
}
```

- Even build number: Build ran and printed `building the application...`. *Screenshot:* `task3_build_even.png`
- Odd build number: Build was skipped by its `when` condition. *Screenshot:* `task3_build_odd.png`

The temporary `when` block was removed in the Task 4 version of the Jenkinsfile.

---

### Task 4: Environment Variables and Credentials

**Step 4.1: Version.** Added an `environment` block after `agent any`:

```groovy
environment {
  NEW_VERSION = '1.3.0'
}
```

The Build stage prints `version: 1.3.0`.
*Screenshot:* `task4_version_console.png`

**Step 4.2: Credential in the environment block.** Created the Username with password credential `Dockerhub-Credentials` (username `lab-docker-user`, dummy password). Added:

```groovy
Dockerhub_Credentials = credentials('Dockerhub-Credentials')
```

and printed `${Dockerhub_Credentials_USR}` and `${Dockerhub_Credentials_PSW}` in Build. The password appears as `****`.
*Screenshot:* `task4_environment_credentials_console.png`

**Step 4.3: Credential inside withCredentials.** Removed the environment binding and bound the credential only inside the build step:

```groovy
withCredentials([usernamePassword(credentialsId: 'Dockerhub-Credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
  echo "Docker Hub username: ${DOCKER_USER}"
  echo "Docker Hub password: ${DOCKER_PASS}"
}
```

Jenkins printed the username and `Docker Hub password: ****`. A Groovy string-interpolation warning appears in the console. This is expected for a practice exercise.
*Screenshot:* `task4_with_credentials_console.png`

---

### Task 5: Package the Application with Maven

**Step 5.1: Maven tool.** In Manage Jenkins → Tools → Maven installations I added `Maven` with Install automatically and version 3.9.10. The existing `maven-3` installation from Lab 12 was left unchanged.
*Screenshot:* `task5_maven_tool_config.png`

**Step 5.2: Use it in the Pipeline.**

```groovy
pipeline {
  agent any
  tools { maven 'Maven' }
  stages {
    stage('Build') {
      steps {
        echo "Building the application..."
        sh 'mvn package'
      }
    }
    stage('Test') {
      steps { echo 'testing the application...' }
    }
    stage('Deploy') {
      steps { echo 'deploying the application...' }
    }
  }
  post {
    always { echo 'Pipeline finished' }
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
  }
}
```

The console shows the Maven package output and `BUILD SUCCESS` (build #15).
*Screenshot:* `task5_maven_package_console.png`

---

### Task 6: Build Parameters

**Step 6.1: Define parameters.** Added after `agent any`:

```groovy
parameters {
  string(name: 'ENVIRONMENT', defaultValue: '1.1.0', description: 'Version to display on prod')
  choice(name: 'VERSION', choices: ['1.1.0', '1.2.0', '1.3.0'], description: 'Select the deployment Version')
  booleanParam(name: 'EXEC_TESTS', defaultValue: true, description: 'Do you want to run tests?')
}
```

The Test stage uses `when { expression { params.EXEC_TESTS } }`. Deploy prints:

```groovy
echo "Deploying version ${params.VERSION}"
echo "Target: ${params.ENVIRONMENT}"
```

**Step 6.2: Run with parameters.** After one Build Now to load the parameters, I used Build with Parameters with `ENVIRONMENT` = `1.1.0` and `VERSION` = `1.2.0`, with `EXEC_TESTS` checked.
*Screenshot:* `task6_build_parameters.png`
*Screenshot:* `task6_tests_enabled_console.png` (Test ran, Deploy printed `Deploying version 1.2.0` and `Target: 1.1.0`)

**Step 6.3: Unchecked EXEC_TESTS.** Ran again with the same values and `EXEC_TESTS` unchecked. Deploy still printed the selected values and the build finished with `SUCCESS`.
*Screenshot:* `task6_tests_skipped_console.png`

---

### Task 7: Groovy Script (In Progress)

**Step 7.1: script.groovy.** Created `script.groovy` in the root of `jenkins-jobs`:

```groovy
def buildApp() {
    echo "App ${params.ENVIRONMENT}..."
    echo 'building the application...'
}

def testApp() {
    echo 'testing the application...'
}

def deployApp() {
    echo "deploying version ${params.VERSION}"
}

return this
```

**Step 7.2: Final Jenkinsfile loaded with `load`.**

```groovy
def gv

pipeline {
    agent any

    parameters {
        string(name: 'ENVIRONMENT', defaultValue: '1.1.0', description: 'Version to display on prod (e.g., 1.1.0, 1.2.0, 1.3.0)')
        choice(name: 'VERSION', choices: ['1.1.0', '1.2.0', '1.3.0'], description: 'Select the deployment Version')
        booleanParam(name: 'EXEC_TESTS', defaultValue: true, description: 'Do you want to run tests?')
    }

    stages {
        stage('init') {
            steps {
                script {
                    gv = load "script.groovy"
                }
            }
        }

        stage('build') {
            steps {
                script {
                    gv.buildApp()
                }
            }
        }

        stage('test') {
            when {
                expression {
                    params.EXEC_TESTS
                }
            }
            steps {
                script {
                    gv.testApp()
                }
            }
        }

        stage('deploy') {
            steps {
                script {
                    gv.deployApp()
                }
            }
        }
    }
}
```

Build #21 confirmed that `init` loads `script.groovy` and that the `build` stage starts. This partial capture is saved as progress evidence only.

**Remaining work:**

- **Step 7.3 (not done):** Replace the deploy stage with an `input` block that asks for `dev`, `staging` or `prod` during the build.
- **Step 7.4 (not done):** Run Build with Parameters (`ENVIRONMENT` = `1.1.0`, `VERSION` = `1.2.0`, `EXEC_TESTS` checked) and capture the console showing `App 1.1.0...`, `building the application...`, `testing the application...`, `deploying version 1.2.0` and `Finished: SUCCESS`. Save it as `task7_groovy_pipeline_console.png`.

---

## 5. Screenshot Checklist

| # | Required file | Status |
|---|---|---|
| 1 | task1_pipeline_script_sandbox.png | Captured |
| 2 | task1_pipeline_scm_config.png | Captured |
| 3 | task1_missing_jenkinsfile.png | Captured |
| 4 | task1_jenkinsfile_on_github.png | Captured |
| 5 | task1_pipeline_success.png | Captured |
| 6 | task2_post_success.png | Captured |
| 7 | task2_post_failure.png | Captured |
| 8 | task3_test_branch_condition.png | Captured |
| 9 | task3_build_even.png | Captured |
| 10 | task3_build_odd.png | Captured |
| 11 | task4_version_console.png | Captured |
| 12 | task4_environment_credentials_console.png | Captured |
| 13 | task4_with_credentials_console.png | Captured |
| 14 | task5_maven_tool_config.png | Captured |
| 15 | task5_maven_package_console.png | Captured |
| 16 | task6_build_parameters.png | Captured |
| 17 | task6_tests_enabled_console.png | Captured |
| 18 | task6_tests_skipped_console.png | Captured |
| 19 | task7_groovy_pipeline_console.png | **Pending** |

---

## 6. Notes and Troubleshooting

- **Missing Jenkinsfile:** The first build fails by design. Commit the Jenkinsfile to the same branch that the job reads (`jenkins-jobs`).
- **Build Now vs Build with Parameters:** After the parameters block is added, Jenkins shows Build with Parameters in the sidebar instead of Build Now. Use Build with Parameters for all later runs.
- **Groovy functions and `load`:** `script.groovy` must sit in the workspace root, next to the Jenkinsfile, and must end with `return this`. If the console shows the old Jenkinsfile stages (for example `Tool Install`), the Jenkinsfile commit did not land on `jenkins-jobs`. Check the first line of the Jenkinsfile on GitHub; it must be `def gv`.
- **BRANCH_NAME:** Empty in a regular Pipeline job, so `env.BRANCH_NAME == 'dev'` is false. This is the expected result for the lab.
- **Secret masking:** Jenkins masks the password as `****`. The `Warning: A secret was passed to "echo" using Groovy String interpolation` line is expected for this practice exercise.
- **Practice credential only:** No real Docker Hub password is used or shown anywhere in this submission.
- **Admin login recovery:** The Jenkins admin login was recovered on the Ubuntu server, and the security settings were restored afterwards. No password is recorded in this README or in the screenshots.
- **Build numbers:** Builds #13 and #14 were deleted by accident. Screenshots show the build numbers that exist in Jenkins.

---

## 7. Final Pipeline Summary

- **Jenkinsfile:** `jenkins-jobs` branch, root. Parameters, `init` (load), `build`, `test` (conditional on `params.EXEC_TESTS`), `deploy`.
- **script.groovy:** `jenkins-jobs` branch, root. Functions `buildApp`, `testApp`, `deployApp`.
- **Maven tool:** `Maven` (3.9.10). Used with `sh 'mvn package'` in the Task 5 Pipeline.
- **Credential:** `Dockerhub-Credentials`, practice only.

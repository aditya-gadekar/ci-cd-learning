# Jenkins Pipelines

## Pipeline as code
A `Jenkinsfile` in the repository gives version history, code review and repeatable builds.

## Declarative vs scripted
**Declarative** uses a fixed `pipeline { }` structure and is easier to read. **Scripted** uses `node { }` with free Groovy and is more flexible. Start with declarative.

## Example
Requires tools named `jdk21` and `maven3` under *Manage Jenkins → Tools*.
```groovy
pipeline {
    agent any
    tools {
        jdk 'jdk21'
        maven 'maven3'
    }
    options {
        timeout(time: 15, unit: 'MINUTES')
        disableConcurrentBuilds()
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build and Test') {
            steps { sh 'mvn -B verify' }
        }
    }
    post {
        always {
            junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
        }
        success {
            archiveArtifacts artifacts: 'target/*.jar'
        }
        failure {
            echo 'Build failed. Check the console output.'
        }
    }
}
```
Use `bat` instead of `sh` on Windows agents.

## Parameters and conditions
```groovy
parameters {
    choice(name: 'ENV', choices: ['dev', 'staging'], description: 'Target')
}
// inside stages
stage('Deploy') {
    when { branch 'main' }
    steps { echo "Deploying to ${params.ENV}" }
}
```
`when { branch ... }` works in multibranch pipelines.

## Credentials
```groovy
withCredentials([string(credentialsId: 'api-token', variable: 'TOKEN')]) {
    sh 'curl -H "Authorization: Bearer $TOKEN" https://example.com'
}
```
Single quotes let the shell read the secret, so Groovy does not insert it into the command.

## Parallel stages
```groovy
stage('Checks') {
    parallel {
        stage('Unit')  { steps { echo 'unit tests' } }
        stage('Style') { steps { echo 'style checks' } }
    }
}
```

## Check yourself
1. What does the `post` section do?
2. Why keep the Jenkinsfile in Git?

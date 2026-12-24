
pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3'
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/VishnuTeja24/jenkins_DevOps-Demo'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package -DskipTests'
            }
        }
    }

    post {
        always {
            // Publish test reports in Jenkins
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'

            // Attach JAR and test reports as build artifacts
            archiveArtifacts(
                artifacts: 'target/*.jar,target/surefire-reports/*.xml,target/surefire-reports/*.txt',
                fingerprint: true,
                allowEmptyArchive: true
            )
        }

        success {
            echo 'Build, tests and packaging completed successfully!'
        }

        failure {
            echo 'Build failed. Check the Jenkins console output and test reports.'
        }
    }
}

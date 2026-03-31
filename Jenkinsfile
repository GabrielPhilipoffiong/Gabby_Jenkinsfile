pipeline {
    agent any

    tools {
        maven "maven3"
    }

    stages {
        // ---------------------------
        stage('Clone Repository') {
            steps {
                git 'https://github.com/GabrielPhilipoffiong/java-web-app-jenkins-docker.git'
            }
        }

        // ---------------------------
        stage('Test and Build') {
            steps {
                sh "mvn clean package"
            }
        }

        // ---------------------------
        stage('Code Quality Analysis') {
            steps {
                // Use the exact SonarQube server name from Jenkins configuration
                withSonarQubeEnv('Sonarqube') {
                    sh "mvn clean verify sonar:sonar"
                }
            }
        }

        // ---------------------------
        stage('Deploy to Artifactory') {
            steps {
                // Inject Nexus credentials for deployment
                withCredentials([usernamePassword(
                    credentialsId: 'nexus_TOKEN', 
                    usernameVariable: 'NEXUS_USER', 
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh "mvn deploy -Dusername=$NEXUS_USER -Dpassword=$NEXUS_PASS"
                }
            }
        }

        // ---------------------------
        stage('Deploy to Tomcat') {
            steps {
                deploy adapters: [tomcat9(
                    credentialsId: 'tomcat_server',  // Jenkins credential for Tomcat
                    path: '', 
                    url: 'http://13.221.168.15:8080/'  // Your Tomcat URL
                )],
                contextPath: 'java-webapp',
                war: 'target/*.war'
            }
        }
    }

    // ---------------------------
    post {
        success {
            echo 'Build, analysis, and deployment completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the logs above for details.'
        }
    }
}

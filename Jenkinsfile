pipeline {
    agent any

    tools {
        maven 'maven'
    }

    environment {
        SONAR_HOST_URL = 'https://sonarcloud.io'
        SONAR_ORGANIZATION = 'layhirayan'
        SONAR_PROJECT_KEY = 'LayhiRayan_jenkins'
        SONAR_TOKEN = credentials('sonarcloud-token')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/LayhiRayan/jenkins.git'
            }
        }

        stage('Build microservices') {
            parallel {
                stage('Car') {
                    steps {
                        dir('car') { bat 'mvn -B clean verify -DskipTests' }
                    }
                }
                stage('Client') {
                    steps {
                        dir('client') { bat 'mvn -B clean verify -DskipTests' }
                    }
                }
                stage('Gateway') {
                    steps {
                        dir('gateway') { bat 'mvn -B clean verify -DskipTests' }
                    }
                }
                stage('Eureka') {
                    steps {
                        dir('server_eureka') { bat 'mvn -B clean verify -DskipTests' }
                    }
                }
            }
        }

        stage('SonarCloud analysis') {
            steps {
                withSonarQubeEnv('SonarCloud') {
                    bat 'mvn -B -f car/pom.xml verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -DskipTests -Dsonar.host.url=https://sonarcloud.io -Dsonar.organization=layhirayan -Dsonar.projectKey=LayhiRayan_jenkins'
                }
            }
        }

        stage('Docker Compose deploy') {
            steps {
                dir('deploy') {
                    bat 'docker compose up -d --build'
                }
            }
        }
    }
}

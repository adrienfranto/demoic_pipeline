pipeline {
    agent any

    stages {
        stage('Clone and Clean Repo') {
            steps {
                bat 'IF EXIST demoic_pipeline rmdir /S /Q demoic_pipeline'
                bat 'git clone https://github.com/adrienfranto/demoic_pipeline.git'
                bat 'mvn clean -f demoic_pipeline/pom.xml'
            }
        }
        stage('Test') {
            steps {
                bat 'mvn test -f demoic_pipeline/pom.xml'
            }
        }
        stage('Deploy') {
            steps {
                bat 'mvn package -f demoic_pipeline/pom.xml'
            }
        }
    }
}

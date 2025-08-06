pipeline {
    agent {label 'node'}
    tools {maven 'maven'}



    stages {
        stage('git') {
            steps {
                 git 'https://github.com/nitish-3690/dicet_tv.git'
            }
        }
        stage('maven'){
            steps {
                sh 'mvn clean package'
            }
        }
        stage('deploy'){
            steps{
                deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'tomcat', path: '', url: 'http://13.203.206.159:8080/')], contextPath: 'case', war: '**/*.war'
            }
        }
    }
}

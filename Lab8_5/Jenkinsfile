pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Run Robot') {
            steps {
                sh '''
                    robot -d results tests/Lab8.robot
                '''
            }
        }
    }
}

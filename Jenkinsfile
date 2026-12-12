pipeline {

    agent any

    stages {

        stage('Checkout') {

            steps {

                git branch: 'master'

                echo 'Source code downloaded successfully!'

                bat 'dir'

            }

        }

    }

}

pipeline {

    agent any

    stages {

        stage('Checkout') {

            steps {

                git branch: 'master',
                    url: 'https://github.com/vicky1blaze/DevOps-repo1.git'

                echo 'Source code downloaded successfully!'

                bat 'dir'

            }

        }

    }

}

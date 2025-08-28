pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'to plan the application development'
      }
    }

    stage('Code') {
      steps {
        echo 'start working on the development'
      }
    }

    stage('Build') {
      parallel {
        stage('Build') {
          steps {
            echo 'to build the code'
          }
        }

        stage('Test') {
          steps {
            echo 'to test the application'
          }
        }

        stage('Deploy') {
          steps {
            echo 'to deploy the application'
          }
        }

        stage('Operate') {
          steps {
            echo 'to access the application'
          }
        }

      }
    }

  }
}
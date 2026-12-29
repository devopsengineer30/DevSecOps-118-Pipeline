pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'Plan for the pipeline'
      }
    }

    stage('Code') {
      steps {
        echo 'Develop the code '
      }
    }

    stage('Build') {
      parallel {
        stage('Build') {
          steps {
            echo 'Build the developed code'
          }
        }

        stage('Test') {
          steps {
            echo 'Test the code'
          }
        }

        stage('Deploy') {
          steps {
            echo 'Deploy the code'
          }
        }

        stage('Release') {
          steps {
            echo 'Release for the prod'
          }
        }

        stage('Operate') {
          steps {
            echo 'Operate the app'
          }
        }

      }
    }

  }
}
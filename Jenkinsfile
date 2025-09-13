pipeline {
  agent any
  stages {
    stage('commit') {
      steps {
        echo 'Hi, this is commit stage'
      }
    }

    stage('build') {
      steps {
        echo 'this is build'
      }
    }

    stage('stage') {
      steps {
        echo 'this is stage'
      }
    }

    stage('test') {
      steps {
        echo 'this is test'
      }
    }

    stage('deploy') {
      parallel {
        stage('deploy') {
          steps {
            echo 'this is deploy'
          }
        }

        stage('operate') {
          steps {
            echo 'this is operate'
          }
        }

      }
    }

  }
}
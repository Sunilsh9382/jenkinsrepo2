pipeline {
  agent any
  stages {
    stage('Stage1') {
      agent any
      steps {
        echo 'Stages1 executed'
        echo 'Stage1 second time'
      }
    }

    stage('Stage2') {
      agent any
      steps {
        echo 'Stage2 excuted'
      }
    }

    stage('Parallel Stages') {
      parallel {
        stage('Stage3') {
          agent any
          steps {
            echo 'Parallel Stage executed'
          }
        }

        stage('Stage4') {
          agent any
          steps {
            echo 'Parallel Stage executed'
          }
        }

      }
    }

  }
}
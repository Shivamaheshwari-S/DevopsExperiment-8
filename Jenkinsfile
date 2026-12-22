pipeline{
  agent any
  stages{
    stage('Checkout source code') {
      steps{
      echo 'Pulling code from git repository'
      checkout scm
    }
  }
  stage('Build and Execute Script') {
    steps{
      echo 'Running app.py'
      bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe app.py'
    }
  }
    stage('Code stability check') {
      steps{
        echo 'Python running successfully'
        bat 'echo "Python Script executed successfully" '
      }
    }
  }
    post{
      success{
        echo 'SUCCESS: CI Pipeline executed successfully'
      }
      failure{
        echo 'FAILURE: failed to build check the errors in log'
      }
    }
  }

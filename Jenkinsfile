pipeline{
  agent { label 'electronics' }

  stages {
    stage ('Hello'){ steps { echo "Hello Jenkins" } }
    stage ('Hello-second'){ steps { echo "Hello Jenkins" } }
  }
  post {
    success{
      echo "Pipeline Pass"
      mail to : "nikhilranjan2501@gmail.com",
      subject : "SUCCESS",
      body:"EMAIL WORKING"
    }
    failure {
      echo "Pipeline failed"
    }
  }
}

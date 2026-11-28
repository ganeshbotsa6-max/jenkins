pipeline {

    agent {
        label '!windows'
    }

    tools {
        jdk 'JDK'
        maven 'M2_HOME'
    }

    options {
        timestamps()
        skipDefaultCheckout(true)
    }

    stages {

        stage('1. Git Checkout') {
            steps {
                checkout scm

                sh '''
                    echo "===== PROJECT FILES ====="
                    ls -la
                    test -f pom.xml
                '''
            }
        }

        stage('2. Check Java, Maven and Git') {
            steps {
                sh '''
                    echo "===== JAVA VERSION ====="
                    java -version

                    echo "===== JAVA HOME ====="
                    echo $JAVA_HOME

                    echo "===== MAVEN VERSION ====="
                    mvn -version

                    echo "===== MAVEN HOME ====="
                    echo $M2_HOME

                    echo "===== GIT VERSION ====="
                    git --version
                '''
            }
        }

        stage('3. Build') {
            steps {
                sh 'mvn -B clean package -DskipTests'
            }
        }

        stage('4. Test') {
            steps {
                sh 'mvn -B test'
            }

            post {
                always {
                    junit allowEmptyResults: true,
                        testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('5. SonarCloud Analysis') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'sonarcloud-token',
                        variable: 'SONAR_TOKEN'
                    )
                ]) {
                    sh '''
                        mvn -B sonar:sonar \
                        -Dsonar.projectKey=ganesh-key \
                        -Dsonar.organization=ganesh-key \
                        -Dsonar.host.url=https://sonarcloud.io
                    '''
                }
            }
        }

        stage('6. Archive WAR') {
            steps {
                archiveArtifacts artifacts: 'target/*.war',
                    fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: BUILD, TEST AND SONARCLOUD ANALYSIS COMPLETED!'
        }

        failure {
            echo 'FAILURE: CHECK THE CONSOLE OUTPUT.'
        }

        always {
            echo 'JENKINS PIPELINE COMPLETED.'
        }
    }
}

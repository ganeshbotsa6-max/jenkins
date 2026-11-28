pipeline {
    agent any

    environment {
        JAVA_HOME = '/usr/lib/jvm/java-21-amazon-corretto.x86_64'
        PATH = "${JAVA_HOME}/bin:/opt/maven/bin:${PATH}"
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

                    if [ ! -f pom.xml ]; then
                        echo "ERROR: pom.xml not found!"
                        exit 1
                    fi
                '''
            }
        }

        stage('2. Check Java and Maven') {
            steps {
                sh '''
                    echo "===== JAVA VERSION ====="
                    java -version

                    echo "===== JAVA HOME ====="
                    echo $JAVA_HOME

                    echo "===== MAVEN VERSION ====="
                    mvn -version

                    echo "===== GIT VERSION ====="
                    git --version
                '''
            }
        }

        stage('3. Build and Test') {
            steps {
                sh '''
                    echo "===== MAVEN BUILD AND TEST ====="
                    mvn -B clean verify
                '''
            }

            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('4. SonarCloud Analysis') {
            steps {
                withSonarQubeEnv('ganesh-sonarqube-server') {
                    sh '''
                        echo "===== SONARCLOUD ANALYSIS ====="

                        mvn -B sonar:sonar \
                            -Dsonar.projectKey=ganesh-key \
                            -Dsonar.organization=ganesh-key \
                            -Dsonar.host.url=https://sonarcloud.io \
                            -Dsonar.token="$SONAR_AUTH_TOKEN"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: BUILD, TEST AND SONARCLOUD ANALYSIS COMPLETED!'
        }

        failure {
            echo 'FAILURE: CHECK JENKINS CONSOLE OUTPUT.'
        }

        always {
            echo 'JENKINS PIPELINE COMPLETED.'
        }
    }
}

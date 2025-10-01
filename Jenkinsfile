pipeline {
    agent any
    
    tools {
        jdk 'JDK21'      // must match your Jenkins Global Tool Config name
        maven 'Maven3'   // must match your Jenkins Global Tool Config name
    }
    
    environment {
        WAR_FILE = "${WORKSPACE}\\target\\roshambo.war"
        TOMCAT_URL = 'http://localhost:7080'
    }
    
    stages {
        stage('Clean Project') {
            steps {
                bat "mvn clean"
            }
        }

        stage('Build Project') {
            steps {
                bat "mvn package"
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                script {
                    def warFilePath = "${WAR_FILE}"
                    echo "WAR file path: ${warFilePath}"

                    if (fileExists(warFilePath)) {
                        echo 'WAR file found, deploying...'

                        withCredentials([usernamePassword(credentialsId: 'tomcat-creds',
                                                          usernameVariable: 'TOMCAT_USER',
                                                          passwordVariable: 'TOMCAT_PASSWORD')]) {
                            bat """
                                curl --upload-file "${warFilePath}" ^
                                --user %TOMCAT_USER%:%TOMCAT_PASSWORD% ^
                                "%TOMCAT_URL%/manager/text/deploy?path=/roshambo&update=true"
                            """
                        }
                    } else {
                        error('WAR file not found!')
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Build completed'
        }
    }
}

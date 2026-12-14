
pipeline {
    agent any

    environment {
        PATH = "C:\\msys64\\ucrt64\\bin;${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out'
            }
        }

        stage('Build') {
    	    steps {
                bat 'if exist build rmdir /s /q build'
                bat 'cmake -S . -B build -G "MinGW Makefiles"'
                bat 'cmake --build build'
            }
        }

        stage('Store Artifact') {
            steps {
                bat '''
                    if not exist C:\\JenkinsArtifacts mkdir C:\\JenkinsArtifacts
                    if not exist C:\\JenkinsArtifacts\\build-%BUILD_NUMBER% mkdir C:\\JenkinsArtifacts\\build-%BUILD_NUMBER%
                    copy build\\MyCppProject.exe C:\\JenkinsArtifacts\\build-%BUILD_NUMBER%\\MyCppProject.exe
                '''
            }
        }
    }
}

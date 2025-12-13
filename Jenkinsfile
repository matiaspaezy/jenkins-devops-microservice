// node {
// 	stage('Build') {
// 		echo "Build"
// 	}
// 	stage('Test') {
// 		echo "Test"
// 	}
// 	stage('Integration Test') {
// 		echo "Integration Test"
// 	}
// }

pipeline {
	agent any
	// agent {
	// 	docker { 
	// 		image 'maven:4.0.0-rc-5-amazoncorretto-25-al2023' 
	// 	}
	// }
	// environment {
	// 	dockerHome = tool 'myDocker'
	// 	mavenHome = tool 'myMaven'
	// 	PATH = "$dockerHome/bin:$mavenHome/bin:$PATH"
	// }

	tool name: 'myMaven', type: 'maven'
	tool name: 'myDocker', type: 'dockerTool'

	stages {
		stage('Build') {
			steps {
				echo "$PATH"
				sh 'mvn --version'
				sh 'docker version'
				echo "Build"
				echo "BUILD_NUMBER - $env.BUILD_NUMBER"
				echo "BUILD_ID - $env.BUILD_ID"
				echo "JOB_NAME - $env.JOB_NAME"
				echo "BUILD_TAG - $env.BUILD_TAG"
				echo "BUILD_URL - $env.BUILD_URL"
			}
		}
		stage('Test') {
			steps {
				echo "Test"
			}
		}
		stage('Integration Test') {
			steps {
				echo "Integration Test"
			}
		}
	}

	post {
		always {
			echo "Run always"
		}

		success {
			echo "Run success"
		}

		failure {
			echo "Run failure"
		}
	}
}

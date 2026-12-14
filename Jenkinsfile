pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    triggers {
        githubPush()
    }

    environment {
        AWS_DEFAULT_REGION = 'us-east-1'
        ECR_REGISTRY = '288839812643.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPOSITORY = 'bluegreen'
        GITHUB_CREDENTIALS_ID = 'github-write'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.SKIP_PIPELINE = sh(
                        script: "git log -1 --pretty=%B | grep -Fq '[skip ci]' && echo true || echo false",
                        returnStdout: true
                    ).trim()
                }
            }
        }

        stage('Build and push image') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                sh '''
                    set -eu
                    export IMAGE_TAG="${BUILD_NUMBER}"
                    export IMAGE_URI="${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}"

                    aws sts get-caller-identity >/dev/null
                    aws ecr get-login-password --region "${AWS_DEFAULT_REGION}" \
                      | docker login --username AWS --password-stdin "${ECR_REGISTRY}"

                    docker build --tag "${IMAGE_URI}" ./demo
                    docker push "${IMAGE_URI}"
                    docker logout "${ECR_REGISTRY}"
                '''
            }
        }

        stage('Update rollout manifest') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                script {
                    env.IMAGE_TAG = env.BUILD_NUMBER
                    env.IMAGE_URI = "${env.ECR_REGISTRY}/${env.ECR_REPOSITORY}:${env.IMAGE_TAG}"
                    withCredentials([
                        gitUsernamePassword(
                            credentialsId: env.GITHUB_CREDENTIALS_ID,
                            gitToolName: 'Default'
                        )
                    ]) {
                        sh '''
                            set -eu

                            image_count=$(grep -c '^[[:space:]]*image:' deployment/rollout.yaml)
                            test "${image_count}" -eq 1
                            sed -i -E "s|^([[:space:]]*image:[[:space:]]*).*$|\\1${IMAGE_URI}|" deployment/rollout.yaml
                            grep -Fq "image: ${IMAGE_URI}" deployment/rollout.yaml

                            git config user.name "Jenkins"
                            git config user.email "jenkins@users.noreply.github.com"
                            git add deployment/rollout.yaml
                            git commit -m "Update rollout image to ${IMAGE_TAG} [skip ci]"
                            git push origin HEAD:main
                        '''
                    }
                }
            }
        }
    }
}

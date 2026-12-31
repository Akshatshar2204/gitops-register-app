pipeline {
    agent { label 'Jenkins-Agent' }

    options { disableConcurrentBuilds() }

    parameters {
        string(name: 'IMAGE_TAG', defaultValue: '', description: 'Image tag to deploy')
    }

    environment {
        DOCKERHUB_USER = 'akshat120210'                                   // your Docker Hub username
        GITOPS_REPO    = 'github.com/Akshatshar2204/gitops-register-app.git' // your GitHub username
    }

    stages {
        stage('Update Image Tag') {
            steps {
                sh '''
                    test -n "$IMAGE_TAG" || { echo "IMAGE_TAG is empty"; exit 1; }
                    sed -i "s|image: .*/register-app:.*|image: $DOCKERHUB_USER/register-app:$IMAGE_TAG|" k8s/deployment.yaml
                    grep "image:" k8s/deployment.yaml
                '''
            }
        }

        stage('Push to Git') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github',
                        usernameVariable: 'GIT_USER', passwordVariable: 'GIT_TOKEN')]) {
                    sh '''
                        git config user.name "jenkins"
                        git config user.email "jenkins@example.com"
                        git add k8s/deployment.yaml
                        git diff --cached --quiet || git commit -m "Deploy $IMAGE_TAG"
                        git push "https://$GIT_USER:$GIT_TOKEN@$GITOPS_REPO" HEAD:main
                    '''
                }
            }
        }
    }
}

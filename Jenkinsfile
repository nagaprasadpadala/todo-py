pipeline {
    agent any

    stages {

        stage('Git pull') {
            steps {
                git branch: 'master', url: 'https://github.com/nagaprasadpadala/todo-py.git'
            }
        }

        // stage('Install Dependencies') {
        //     steps {
        //         sh '''
        //         python3 -m venv venv
        //         . venv/bin/activate
        //         pip install --upgrade pip
        //         pip install -r requirements.txt
        //         '''
        //     }
        // }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t todo-py:${BUILD_NUMBER} .'
            }
        }
        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'todo', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                    echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USER" --password-stdin
                    docker tag todo-py:${BUILD_NUMBER} nagaprasadpadala/todo-py:${BUILD_NUMBER}
                    docker push nagaprasadpadala/todo-py:${BUILD_NUMBER}
                    docker logout
                    '''
                }
            }
        }
        stage('Deploy to Kubernetes') {
    steps {
        sh """
        kubectl apply -f k8s/deployment.yml
        kubectl apply -f k8s/service.yml

        kubectl set image deployment/todo-app \
        todo-app=nagaprasadpadala/todo-py:${BUILD_NUMBER} \
        -n webapps

        kubectl rollout status deployment/todo-app -n webapps
        sh "kubectl get svc -n webapps"
        """
    }
}

    }
}
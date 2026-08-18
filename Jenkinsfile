pipeline {
    agent {
        docker {
            image 'postman/newman:latest' 
            args '--entrypoint='
        }
    }

    parameters {
        booleanParam(name: 'collection1', defaultValue: false, description: 'lancer la collection_1')

        booleanParam(name: 'collection2', defaultValue: false, description: 'lancer la collection_2')
    }

    stages {
        stage('lancement des collections') {
            steps {
                script {
                    if(params.collection1){
                        sh "newman run Test2_collection.json"
                    }
                    else if(params.collection2){
                        sh "newman run Test5_collection.json -e preprod_environment.json"
                    }
                    else{
                        sh "newman run Test2_collection.json"
                        sh "newman run Test5_collection.json -e preprod_environment.json"
                    }
                }
            }
        }
    }
}

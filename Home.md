**# # **### ## Pipeline DevOps Jenkins****

**Jornada:**

Código no Git
Jenkins puxando
Build rodando
Container subindo
App funcionando

**Arquitetura **
Git (repo) → Jenkins → Docker build → Container rodando

Stack:

Jenkins
Docker
Git

**1. Subir o Jenkins via container**

docker run -d \
  --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts

Acesse:

http://localhost:8080

Pegue a senha inicial:

docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

**2. Instalar plugins essenciais**

Dentro do Jenkins:

Git plugin
Pipeline
Docker Pipeline (opcional, mas ajuda)

**3. Criar app simples (exemplo)**

Estrutura:

app/
 ├── app.py
 ├── Dockerfile
 └── Jenkinsfile
app.py
from flask import Flask
app = Flask(__name__)

@app.route("/")
def home():
    return "Jenkins Pipeline OK!"

app.run(host="0.0.0.0", port=5000)
Dockerfile
FROM python:3.10
WORKDIR /app
COPY . .
RUN pip install flask
CMD ["python", "app.py"]

**4. Jenkinsfile (pipeline simples)**

Aqui está o principal:

pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/SEU-USUARIO/SEU-REPO.git'
            }
        }

        stage('Build Docker') {
            steps {
                sh 'docker build -t app-jenkins .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker rm -f app-jenkins || true
                docker run -d -p 5000:5000 --name app-jenkins app-jenkins
                '''
            }
        }
    }
}

**5. Criar Job no Jenkins**

New Item
Nome: pipeline-demo
Tipo: Pipeline
Em Pipeline script:
Use: "Pipeline script from SCM"
SCM: Git
URL: seu repositório

**6. Executar**

Clique em Build Now

Resultado

Se tudo deu certo:

Acesse:

http://localhost:5000

Você verá:

Jenkins Pipeline OK!
Como apresentar isso rápido

Isso já demonstra CI/CD completo em poucos minutos
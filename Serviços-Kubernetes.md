# Seq logging

## Serviço: Seq Service

- Descrição: O serviço Seq é responsável por disponibilizar um serviço de registro de logs e eventos.
- Nome: seq-service
- Namespace: crawler-bot
- Porta: 5341 (TCP)
- Seletor: app: seq

## Deployment: Seq Deployment

- Descrição: O deployment Seq é responsável por criar e gerenciar um pod que executa a imagem "datalust/seq:latest" para o serviço Seq.
- Nome: seq-deployment
- Namespace: crawler-bot
- Réplicas: 1
- Seletor: app: seq
- Contêineres:
  - Nome: seq
  - Imagem: datalust/seq:latest
  - Porta do Contêiner: 80
  - Variável de Ambiente:
    - Nome: ACCEPT_EULA
      - Valor: "Y"
  - Volume de Montagem:
    - Nome: seq-data
      - Caminho de Montagem: /data
- Volumes:
  - Nome: seq-data
    - Tipo: emptyDir

## ConfigMap: Seq ConfigMap

- Descrição: O ConfigMap Seq é responsável por armazenar a configuração do serviço Seq.
- Nome: seq-configmap
- Namespace: crawler-bot
- Dados:
  - log_url: seq-service.crawler-bot.svc.cluster.local:5341

## Docker(locally)
```shell
docker run -d --restart unless-stopped -p 5341:80 --name seq -e ACCEPT_EULA=Y datalust/seq:latest
```

# RabbitMQ

## RabbitMQCluster: production-rabbitmqcluster

- Descrição: O RabbitMQCluster representa um cluster RabbitMQ para o ambiente de produção.
- Nome: production-rabbitmqcluster
- Namespace: crawler-bot
- Réplicas: 3
- Recursos:
  - Requisições:
    - CPU: 500m
    - Memória: 1Gi
  - Limites:
    - CPU: 1
    - Memória: 2Gi
- Configurações Adicionais do RabbitMQ:
  - log.console.level: info
  - channel_max: 1700
  - default_user: guest
  - default_pass: guest
  - default_user_tags.administrator: true
- Serviço:
  - Tipo: LoadBalancer

## ConfigMap: rabbitmq-configmap

- Descrição: O ConfigMap rabbitmq-configmap é responsável por armazenar a configuração do RabbitMQ.
- Nome: rabbitmq-configmap
- Namespace: crawler-bot
- Dados:
  - hostname: rabbitmq-bugsearch.eastus.cloudapp.azure.com
  - port: "5672"
  - exchange: BugSearch

## Secret: rabbitmq-creds

- Descrição: A Secret rabbitmq-creds é responsável por armazenar as credenciais do RabbitMQ.
- Nome: rabbitmq-creds
- Namespace: crawler-bot
- Dados:
  - username: Z3Vlc3Q= (username em formato codificado em Base64)
  - password: Z3Vlc3Q= (password em formato codificado em Base64)

Essas informações descrevem a estrutura e as configurações do serviço RabbitMQ no ambiente de produção, incluindo o RabbitMQCluster, o ConfigMap e a Secret associada. Certifique-se de adaptar a documentação às necessidades específicas do seu ambiente Kubernetes e às configurações utilizadas.

## Docker(locally)
```shell
docker run -d -p 5672:5672 -p 15672:15672 --name rabbitmq rabbitmq:3-management
```

# OpenAI

## Secret: openai-creds

- Descrição: A Secret openai-creds é responsável por armazenar as credenciais da API do OpenAI.
- Nome: openai-creds
- Namespace: crawler-bot
- Dados:
  - apikey: ************* (chave censurada)

Essas informações descrevem a estrutura e as configurações do Secret que contém as credenciais da API do OpenAI. Certifique-se de manter a chave API confidencial e de adaptar a documentação às necessidades específicas do seu ambiente Kubernetes e às configurações utilizadas.

# MongoDB

## Deployment: mongo-express

- Descrição: O Deployment mongo-express é responsável por criar e gerenciar um pod que executa a imagem "mongo-express" para fornecer uma interface web para o banco de dados MongoDB.
- Nome: mongo-express
- Namespace: crawler-bot
- Réplicas: 1
- Labels:
  - app: mongo-express
- Seletor: app: mongo-express
- Template:
  - Labels:
    - app: mongo-express
  - Containers:
    - Nome: mongo-express
    - Imagem: mongo-express
    - Porta do Contêiner: 8081
    - Variáveis de Ambiente:
      - ME_CONFIG_MONGODB_ADMINUSERNAME: [Referência de Chave Secreta] (nome do campo de usuário da administração MongoDB)
      - ME_CONFIG_MONGODB_ADMINPASSWORD: [Referência de Chave Secreta] (nome do campo de senha da administração MongoDB)
      - ME_CONFIG_MONGODB_SERVER: [Referência de Chave do ConfigMap] (nome do campo de URL do servidor MongoDB)

## Service: mongo-express-service

- Descrição: O Service mongo-express-service é responsável por expor o Deployment mongo-express para acesso externo.
- Nome: mongo-express-service
- Namespace: crawler-bot
- Seletor: app: mongo-express
- Tipo: LoadBalancer
- Portas:
  - Protocolo: TCP
  - Porta do Service: 80
  - Porta de Destino: 8081
  - NodePort: 30000

Certifique-se de adaptar a documentação às necessidades específicas do seu ambiente Kubernetes e às configurações utilizadas.

## Docker(locally)
```shell
docker run -d -p 27017:27017 --name mongodb -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=senha_admin mongo:4.4.18
```

# Mongo-Express

## ConfigMap: mongodb-configmap

- Descrição: O ConfigMap mongodb-configmap armazena as configurações do MongoDB.
- Nome: mongodb-configmap
- Namespace: crawler-bot
- Dados:
  - database_url: mongodb-service.crawler-bot.svc.cluster.local:27017
  - database: BugSearchDBV2
  - collection_event_crawler: eventcrawler
  - collection_dictionary: dictionary

## Deployment: mongo

- Descrição: O Deployment mongo é responsável por criar e gerenciar um pod que executa a imagem "mongo:4.4.18" para fornecer um banco de dados MongoDB.
- Nome: mongo
- Namespace: crawler-bot
- Labels: app: mongo
- Réplicas: 1
- Seletor: app: mongo
- Estratégia: (padrão)
- Template:
  - Labels: app: mongo
  - Containers:
    - Nome: mongo
    - Imagem: mongo:4.4.18
    - Args: ["--dbpath","/data/db"]
    - Probe de Integridade (Liveness Probe):
      - Comando Exec: mongo --disableImplicitSessions --eval "db.adminCommand('ping')"
      - Atraso Inicial: 30 segundos
      - Período: 10 segundos
      - Tempo Limite: 5 segundos
      - Sucesso Mínimo: 1
      - Falha Máxima: 6
    - Probe de Prontidão (Readiness Probe):
      - Comando Exec: mongo --disableImplicitSessions --eval "db.adminCommand('ping')"
      - Atraso Inicial: 30 segundos
      - Período: 10 segundos
      - Tempo Limite: 5 segundos
      - Sucesso Mínimo: 1
      - Falha Máxima: 6
    - Variáveis de Ambiente:
      - MONGO_INITDB_ROOT_USERNAME: [Referência de Chave Secreta] (nome do campo de usuário raiz do MongoDB)
      - MONGO_INITDB_ROOT_PASSWORD: [Referência de Chave Secreta] (nome do campo de senha raiz do MongoDB)
    - VolumeMounts:
      - Nome: mongo-data-dir
      - Mount Path: /data/db
  - Volumes:
    - Nome: mongo-data-dir
    - PersistentVolumeClaim:
      - Claim Name: mongo-data

## PersistentVolume: mongo-data-pv

- Descrição: O PersistentVolume mongo-data-pv é responsável por fornecer armazenamento persistente para os dados do MongoDB.
- Nome: mongo-data-pv
- Namespace: crawler-bot
- Modos de Acesso: ReadWriteOnce
- Capacidade: 1Gi
- Host Path: /data/mongo

## PersistentVolumeClaim: mongo-data

- Descrição: O PersistentVolumeClaim mongo-data é responsável por reivindicar o volume persistente para os dados do MongoDB.
- Nome: mongo-data
- Namespace: crawler-bot
- Modos de Acesso: ReadWriteOnce
- Recursos:
  - Requisições:
    - Armazenamento: 1Gi

## Secret: mongo-creds

- Descrição: O Secret mongo-creds é responsável por armazenar as credenciais do MongoDB.
- Nome: mongo-creds
- Namespace: crawler-bot
- Dados:
  - username: ********** (valor censurado)
  - password: ********** (valor cens

urado)

## Service: mongodb-service

- Descrição: O Service mongodb-service é responsável por expor o Deployment mongo para acesso externo.
- Nome: mongodb-service
- Namespace: crawler-bot
- Labels: app: mongo
- Portas:
  - Protocolo: TCP
  - Porta do Service: 80
  - Porta de Destino: 27017
  - Seletor: app: mongo
  - Cluster IP: None

Certifique-se de adaptar a documentação às necessidades específicas do seu ambiente Kubernetes e às configurações utilizadas.
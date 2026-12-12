DevOps AWS API

API Java com integração contínua no GitHub Actions e implantação no Amazon ECS Fargate






Desenvolvi uma API em Spring Boot para acompanhar uma mudança de código desde os testes até a execução na AWS. Usei uma única rota, GET /hello, para comparar a resposta esperada no teste automatizado com a resposta da aplicação em nuvem.

Resultado da implantação — O serviço ECS iniciou uma tarefa no Fargate, sem tarefas pendentes. Consultei o IP público da tarefa e recebi a mensagem esperada da API.

O GitHub Actions automatiza os testes, a construção da imagem Docker e a publicação no Amazon ECR. Fiz a primeira implantação pelo console da AWS.

Arquitetura · Decisões técnicas · Execução local

Arquitetura

flowchart TD
    A["Push na branch master"] --> B["GitHub Actions"]
    B --> C["Maven · JUnit 5 · MockMvc"]
    C --> D["Build da imagem Docker"]
    B --> E["AWS IAM e STS via OIDC"]
    D --> F["Publicação no Amazon ECR"]
    E -->|Credenciais temporárias| F
    F -->|Imagem selecionada no deploy manual| G["Amazon ECS Fargate"]
    H["Cliente HTTP"] -->|GET /hello pelo IP da tarefa| G

O diagrama mostra o fluxo usado na primeira implantação. O Application Load Balancer (ALB) já foi criado e ainda precisa ser conectado ao serviço ECS.

Decisões técnicas

Decisão

Motivo

Testar o contrato HTTP com MockMvc

Verificar o status 200 OK e o texto da resposta sem iniciar um servidor HTTP real.

Separar compilação e execução no Dockerfile

Compilar e testar com Maven e JDK 21, depois copiar apenas o JAR para a imagem com JRE 21.

Autenticar o GitHub Actions via OIDC

Obter credenciais temporárias do AWS STS sem armazenar chaves permanentes da AWS no workflow.

Usar destinos do tipo IP no Target Group

Direcionar o tráfego para a interface de rede de cada tarefa Fargate em modo awsvpc.

Como resolvi a falha de autenticação na AWS

Durante a publicação da imagem, o workflow falhou na chamada sts:AssumeRoleWithWebIdentity. Investiguei a identidade OIDC apresentada pelo GitHub Actions e corrigi a etapa de autenticação. Com as credenciais temporárias, o workflow conseguiu publicar a imagem no registro privado do ECR.

Execução local

A partir da raiz do repositório, entre na pasta da aplicação. O nome do diretório no projeto é devpos-aws-api.

cd devpos-aws-api

Escolha uma das opções abaixo e mantenha a porta 8081 livre.

Com JDK 21 e Maven Wrapper

No Linux ou macOS, execute os testes e inicie a API.

./mvnw test
./mvnw spring-boot:run

No Windows, use o PowerShell.

.\mvnw.cmd test
.\mvnw.cmd spring-boot:run

Com Docker

docker build -t devops-aws-api:1.0 .
docker run --rm --name devops-api -p 8081:8081 devops-aws-api:1.0

Verificar a resposta

Em outro terminal, consulte a rota ou abra localhost:8081/hello no navegador.

curl -i http://localhost:8081/hello

A resposta esperada é HTTP 200 OK com o seguinte corpo.

Olá! Minha API DevOps AWS está funcionando!

Onde conferir a implementação

Caminhos relativos à raiz do repositório.

Arquivo

O que conferir

ci.yml

Etapas do pipeline, autenticação OIDC e publicação no ECR

Dockerfile

Separação entre as etapas de build e execução

HelloController.java

Implementação da rota

HelloControllerTest.java

Verificações do status e do corpo da resposta

pom.xml

Dependências e configuração do build

<details>
<summary><strong>Ambiente AWS usado na validação</strong></summary>

Componente

Configuração

Região

us-east-1 (Norte da Virgínia)

Cluster e serviço

devops-aws-cluster e devops-aws-service

Definição da tarefa

devops-aws-task:1 · Linux x86_64 · 0,25 vCPU · 1 GiB

Rede

VPC · awsvpc · porta TCP 8081

Balanceamento

devops-aws-alb em quatro zonas de disponibilidade · integração pendente

Target Group

devops-api-tg · IP · HTTP na porta 8081 · health check em /hello

CloudWatch Logs

/ecs/devops-aws-task · driver configurado, recebimento dos logs a validar

O IP público da tarefa pode mudar a cada implantação. O teste pelo IP registra a validação inicial e não representa um endereço permanente da API.

</details>

Ailton Ferreira da Cruz Junior · @Ailton-Tech

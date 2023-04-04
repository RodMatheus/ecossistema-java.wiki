# Introdução

Bem vindo ao repositório!
Este é um projeto com finalidade educativa com o objetivo de estabelecer referências de implementação com novas tecnologias voltadas ao ambiente Java. A ideia é que tenhamos nele diversos microsserviços feitos tanto em Spring quanto Quarkus, juntamente com as soluções/ferramentas referência no mercado como:

* Keycloak para oAuth2
* Redis para cache
* Kafka para filas
* Postgres para bancos de dados
* ELK (Elasticsearch/Logstash/Kibana) para Logs
* Prometheus e Grafana para monitoramento

# O projeto
O repositório será dividido entre ferramentas comuns para o ecossistema que estarão na raiz e configuradas para que sua subida seja executada a partir de um Docker-compose e os nossos microsserviços, que terão também em suas pastas **_infra-local_** o mesmo padrão de configuração para que tenhamos tudo o que é necessário na subida do serviço. 
Futuramente darei também a opção para que seja feita a subida de todos o serviços do ecossistema a partir do Compose na raiz, para que tenhamos o ambiente completo levantado de maneira simples e prática. Enquanto isso, serão apenas as ferramentas e após isso, cada serviço deverá ser levantado em sua IDE de preferência.

## Raiz
Aqui mostrarei quais ferramentas teremos em comum para todos os microsserviços e caso seja necessário a configuração dos mesmos.

### [Keycloak](https://www.keycloak.org/)
É uma solução de Single-Sign On patrocinada pela [Red Hat](https://www.redhat.com/pt-br) e feito para trabalhar em conjunto com sua aplicação em implementações mais comuns de autenticação e de autorização. Utilizaremos o Keycloak como solução para estabelecermos segurança na comunicação entre serviços utilizando também o protocolo oAuth2.

### [Redis](https://redis.io/)
Redis é um banco de dados Opensource estruturado no formato de chave-valor, muito usado para cache de dados, devido a sua agilidade do mecanismo de busca e processamento de informações.

### [Apache Kafka](https://kafka.apache.org/)
...

### [PostgreSQL](https://www.postgresql.org/)
...

### [ELK Stack](https://www.elastic.co/pt/what-is/elk-stack)
É um conjunto de soluções (Elasticsearch, Logstash e Kibana) que será utilizado para o envio e agrupamento de logs de todos os serviços. O Elasticsearch é um mecanismo de busca e análise, o Logstash é uma pipeline responsável pelo processamento dos logs e posteriormente visualizados os dados através de dashboards disponibilizados pelo Kibana.

### [Prometheus](https://prometheus.io/)
...

### [Grafana](https://grafana.com/)
...




#### Infraestrutura local
Caso execução da infra seja em ambiente linux, o seguinte comando deverá ser executado dentro da instalação linux seja ela nativa ou via WSL, seguindo a recomendação da documentação [documentação ](https://docs.sonarqube.org/9.8/setup-and-upgrade/configure-and-operate-a-server/environment-variables/#elasticsearch): `sysctl -w vm.max_map_count=262144`
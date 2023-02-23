# Introdução

Bem vindo ao repositório!
Este é um projeto com finalidade educativa com o objetivo de estabelecer referências de implementação com novas tecnologias voltadas ao ambiente Java. A ideia é que tenhamos nele diversos microsserviços feitos tanto em Spring quanto Quarkus, juntamente com as soluções/ferramentas referência no mercado como:

* Keycloak para oAuth2
* Redis para cache
* Kafka para filas
* Postgres para bancos de dados
* ELK (Elasticsearch/Logstash/Kibana) para Logs
* Prometheus e Grafana para monitoramento

# [Keycloak](https://www.keycloak.org/)
## O que é?
É uma solução de Single-Sign On patrocinada pela [Red Hat](https://www.redhat.com/pt-br) e feito para trabalhar em conjunto com sua aplicação em implementações mais comuns de autenticação e de autorização.

Logo abaixo descreverei tudo que é necessário para a configuração do nosso Authorization Server. Utilizaremos o Keycloak como solução para este ponto e toda a comunicação de segurança entre serviços deverá ser estabelecida utilizando o protocolo oAuth2.
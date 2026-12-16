# APIJava

APIs REST em Java com Spring Boot desenvolvidas durante o curso Ford Enter (SENAI Ipiranga).

## Projetos

- **blogPessoal** — API de blog pessoal: usuários (com login e segurança), temas e postagens.
  Controllers: Usuario, Tema, Postagem. Porta 8088, MySQL `dbblogpessoal`.
- **gmstore/gmStore** — API de loja (compradores etc.). Porta 8080, MySQL `dbgmstore`.

## Tecnologias

Java, Spring Boot, Spring Data JPA, Spring Security (blogPessoal), MySQL, Maven.

## Como rodar

1. Tenha o MySQL rodando localmente.
2. Defina a variável de ambiente `DB_PASSWORD` com a senha do seu MySQL
   (opcionalmente `DB_USERNAME`, padrão `root`).
3. Entre na pasta do projeto e rode:

```bash
cd blogPessoal
./mvnw spring-boot:run
```

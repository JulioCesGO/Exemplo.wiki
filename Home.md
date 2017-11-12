Welcome to the Exemplo wiki!

### Requerimentos

* PostgresSQL 9
* NodeJS

### Primeiros passos

Apos realizar o clone, executar : 

**mvnw install**

depois, deve fazer uma copia do arquivo: 

**/src/main/resources/aplication.properties.padrao**

para

**/src/main/resources/aplication.properties**

Caso tenha uma configuração de banco diferente , deve ser feita no arquivo, pois nele esta concentrada toda configuração do projeto.

### Executar

O comando para executar é:

**mvnw spring-boot:run -lp Exemplo-web**




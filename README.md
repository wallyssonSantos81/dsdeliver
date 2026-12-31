# DSDeliver

Projeto de estudo em Java, desenvolvido durante os estudos do curso DevSuperior, que consulta pedidos e produtos de um banco de dados PostgreSQL usando JDBC puro (sem ORM) e imprime o resultado no console.

O programa executa uma consulta com `JOIN` entre as tabelas `tb_order`, `tb_order_product` e `tb_product`, monta os objetos em memória agrupando os produtos de cada pedido e exibe pedidos e produtos no terminal. É um exercício de acesso a dados com JDBC, não uma aplicação web completa — não há endpoints nem interface neste repositório.

## O que o código faz

- `Program` — classe principal: abre a conexão, executa a consulta SQL, instancia pedidos e produtos a partir do `ResultSet` e imprime tudo no console.
- `DB` / `DbException` — utilitário de conexão JDBC que lê as configurações do arquivo `db.properties`.
- `Order` — pedido com latitude, longitude, momento, status e lista de produtos.
- `Product` — produto com nome, preço, descrição e URL da imagem.
- `OrderStatus` — enum com os estados `PENDING` e `DELIVERED`.

## Tecnologias

- Java 17
- JDBC (driver PostgreSQL 42.6.0)
- Spring Boot 3.4.0 (dependências Spring Web e Spring Data JPA declaradas no `pom.xml`, embora a consulta seja feita com JDBC puro)
- H2 (dependência de runtime declarada no `pom.xml`)
- Maven (com Maven Wrapper)

## Estrutura

```text
src/main/java/com/devsuperior/
├── dsdeliver/
│   └── Program.java        # classe principal (consulta e impressão)
├── db/
│   ├── DB.java             # conexão JDBC a partir de db.properties
│   └── DbException.java
└── entiteis/
    ├── Order.java
    ├── OrderStatus.java
    └── Product.java
src/main/resources/
├── application.properties
└── db.properties.example   # modelo sem credenciais — copie para db.properties (ignorado pelo Git) e preencha localmente
```

## Como executar

Pré-requisitos:

- Java 17 instalado;
- Um banco PostgreSQL acessível, com as tabelas `tb_order`, `tb_order_product` e `tb_product` já criadas e populadas (o script de criação das tabelas não está neste repositório);
- Criar o arquivo local `src/main/resources/db.properties` a partir do `db.properties.example` (na mesma pasta), preenchendo a URL (`dburl`) e as credenciais do seu banco — o `db.properties` é ignorado pelo Git e não deve ser versionado.

Com isso configurado, execute a classe principal `com.devsuperior.dsdeliver.Program` pela sua IDE ou compile o projeto com o Maven Wrapper:

```bash
./mvnw compile
```

No Windows:

```bat
mvnw.cmd compile
```

## Autor

Wallisson Santos

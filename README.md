# Baozi Store — API REST (UNINTER)

API REST desenvolvida em **Java 17**, **Spring Boot**, **Spring Data JPA** e banco relacional **H2** (com suporte configurado para **MySQL**), seguindo o padrão MVC do Spring para a disciplina de **Desenvolvimento Web Back-End**.

- **Aluno:** Nicolas Soares
- **RU:** 5474714
- **Curso:** CST Análise e Desenvolvimento de Sistemas

## Estrutura do Projeto

```
src/main/java/com/baozistore/
├── BaoziStoreApplication.java
├── model/
│   ├── Cliente.java
│   ├── Produto.java
│   └── Pedido.java
├── repository/
│   ├── ClienteRepository.java
│   ├── ProdutoRepository.java
│   └── PedidoRepository.java
└── controller/
    ├── ClienteController.java
    ├── ProdutoController.java
    └── PedidoController.java
```

## Endpoints

### Clientes (`/clientes`)
- `POST /clientes` — Cadastrar cliente
- `GET /clientes` — Listar todos os clientes
- `GET /clientes/{id}` — Consultar cliente por ID
- `PUT /clientes/{id}` — Atualizar cliente por ID
- `DELETE /clientes/{id}` — Remover cliente por ID

### Produtos (`/produtos`)
- `POST /produtos` — Cadastrar produto
- `GET /produtos` — Listar todos os produtos
- `GET /produtos/{id}` — Consultar produto por ID
- `PUT /produtos/{id}` — Atualizar produto por ID
- `DELETE /produtos/{id}` — Remover produto por ID

### Pedidos (`/pedidos`)
- `POST /pedidos` — Registrar pedido
- `GET /pedidos` — Listar todos os pedidos
- `GET /pedidos/{id}` — Consultar pedido por ID
- `PUT /pedidos/{id}` — Atualizar pedido por ID
- `DELETE /pedidos/{id}` — Remover pedido por ID

## Como Executar

```bash
./mvnw spring-boot:run
```

A API ficará disponível em `http://localhost:8080`.
O arquivo `baozi-store.postman_collection.json` pode ser importado diretamente no Postman.

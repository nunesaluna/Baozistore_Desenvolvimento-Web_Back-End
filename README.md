# 🥟 Baozi Store - API REST

API RESTful desenvolvida para um trabalho acadêmico em **Java com Spring Boot**, focada no gerenciamento básico de clientes, produtos e pedidos de uma loja fictícia especializada em pãezinhos chineses (*Baozi*).

O projeto aplica o padrão arquitetural **MVC**, persistência relacional com **Spring Data JPA / Hibernate** e boas práticas de comunicação HTTP com respostas padronizadas em **JSON**.


---

## 🚀 Tecnologias Utilizadas

* **Java 17**
* **Spring Boot 4** (Spring Web, Spring Data JPA)
* **MySQL** (Banco de dados relacional)
* **Maven** (Gerenciamento de dependências)
* **Postman** (Testes e validação dos endpoints)

---

## 🏗️ Arquitetura do Projeto

O código foi estruturado seguindo a separação de responsabilidades:

```text
src/main/java/com/example/baozistore
├── controller   # Controladores REST (@RestController) e mapeamento de rotas
├── model        # Entidades JPA (@Entity) mapeadas para o banco de dados
└── repository   # Interfaces de acesso a dados estendendo JpaRepository
```

---

## 📌 Entidades e Modelo de Dados

### 1. Cliente (`/clientes`)

| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | `Long` | Identificador único (Chave Primária, auto-incremento) |
| `nome` | `String` | Nome completo ou identificação do cliente |
| `clienteDesde` | `LocalDate` | Data de cadastro no formato `AAAA-MM-DD` |

### 2. Produto (`/produtos`)

| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | `Long` | Identificador único (Chave Primária, auto-incremento) |
| `nome` | `String` | Nome do produto |
| `preco` | `BigDecimal` | Valor unitário do item |
| `estoque` | `Boolean` | Disponibilidade em estoque (`true` ou `false`) |

### 3. Pedido (`/pedidos`)

| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | `Long` | Identificador único (Chave Primária, auto-incremento) |
| `clienteId` | `Long` | ID do cliente comprador |
| `produtoId` | `Long` | ID do produto solicitado |
| `quantidade` | `Integer` | Quantidade de unidades no pedido |

---

## 🔗 Endpoints da API

Todos os recursos (`clientes`, `produtos` e `pedidos`) seguem o mesmo padrão de operações CRUD:

| Método | Rota | Descrição | Retorno Esperado |
| :--- | :--- | :--- | :--- |
| `POST` | `/{recurso}` | Cadastra um novo registro | `201 Created` |
| `GET` | `/{recurso}` | Lista todos os registros cadastrados | `200 OK` |
| `GET` | `/{recurso}/{id}` | Busca um registro específico pelo ID | `200 OK` / `404 Not Found` |
| `PUT` | `/{recurso}/{id}` | Atualiza os dados de um registro existente | `200 OK` / `404 Not Found` |
| `DELETE` | `/{recurso}/{id}` | Remove um registro pelo ID | `204 No Content` / `404 Not Found` |

*(Substitua `{recurso}` por `clientes`, `produtos` ou `pedidos`).*

---

## 🧪 Exemplos de Requisição (JSON)

**Criar Produto (`POST /produtos`)**
```json
{
  "nome": "Baozi Tradicional de Carne",
  "preco": 12.50,
  "estoque": true
}
```

**Registrar Pedido (`POST /pedidos`)**
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 4
}
```

---

## ⚙️ Como Executar o Projeto Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/nunesaluna/Baozistore_Desenvolvimento-Web_Back-End.git
   ```
2. **Configure o banco de dados:**
   * Certifique-se de ter o **MySQL** rodando na porta `3306`.
   * Ajuste o usuário e senha no arquivo `src/main/resources/application.properties` se necessário (o banco `bd_baozi` é criado automaticamente ao iniciar).
3. **Execute a aplicação:**
   * Abra o projeto na sua IDE (Eclipse, IntelliJ ou VS Code) e execute a classe `BaozistoreApplication.java`.
   * A API estará disponível em `http://localhost:8080`.

---

## 👩‍💻 Autora

Desenvolvido por **Natalia Nunes Alves** — [LinkedIn](https://www.linkedin.com/in/natalia-nunes-alves/)
 

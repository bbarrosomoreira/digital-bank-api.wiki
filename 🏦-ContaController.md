📄 **PT-BR | EN-US**

---

## 🇧🇷 ContaController – Descrição

Este controller gerencia as contas bancárias dos clientes, incluindo abertura, consulta e operações básicas. Ele permite criar contas de diferentes tipos (Corrente, Poupança, Internacional) vinculadas ao cliente autenticado, além de permitir a consulta e listagem de contas pelo administrador.

---

## 🇺🇸 ContaController – Description

This controller manages clients' bank accounts, including creation, retrieval, and basic operations. It allows the creation of different types of accounts (Current, Savings, International) linked to the authenticated client, as well as account listing and management by administrators.

---

## 📥 Endpoints

| Método | Endpoint                      | Acesso        | Descrição (PT-BR)                                        | Description (EN-US)                                     |
|--------|-------------------------------|---------------|-----------------------------------------------------------|----------------------------------------------------------|
| POST   | `/contas`         | CLIENTE       | Cria uma nova conta para o cliente logado                | Creates a new account for the logged-in client           |
| GET    | `/contas/tipos`               | ADMIN/CLIENTE | Lista todos os tipos de contas do banco                | Lists all types of bank accounts               |
| GET    | `/contas/minhas-contas`       | CLIENTE       | Lista todas as contas do cliente logado                  | Lists all accounts of the logged-in client               |
| GET    | `/contas`                     | ADMIN         | Lista todas as contas do banco                           | Lists all bank accounts                                  |
| GET    | `/contas/cliente/{id_cliente}`  | ADMIN/CLIENTE | Retorna conta por ID do cliente (cliente só acessa as próprias)   | Returns account by client ID (client can only access their own) |
| GET    | `/contas/{id_conta}`        | ADMIN/CLIENTE | Retorna conta por ID da conta (cliente só acessa as próprias)     | Returns account by account ID (client can only access their own) |
| DELETE | `/contas/cliente/{id_cliente}`   | ADMIN         | Exclui conta por ID do cliente                               | Deletes an account by client ID      |
| POST    | `/contas/{id_conta}/deposito`   | ADMIN/CLIENTE | Realiza um depósito na conta        | Makes a deposit into the account                |
| POST    | `/contas/{id_conta}/transferencia`   | ADMIN/CLIENTE | Realiza uma transferência entre contas        | Performs a transfer between accounts                |
| POST    | `/contas/{id_conta}/pix`   | ADMIN/CLIENTE | Faz um PIX de uma conta para outra        | Sends a PIX from one account to another            |
| GET    | `/contas/{id_conta}/saldo`        | ADMIN/CLIENTE | Retorna saldo por ID da conta (cliente só acessa as próprias)     | Returns balance by account ID (client can only access their own) |
| POST    | `/contas/{id_conta}/saque`   | ADMIN/CLIENTE | Realiza um saque na conta        | Performs a withdrawal from the account                |
| PUT  | `/contas/{id_conta}/manutencao`   | ADMIN         | Debita tarifa mensal de manutenção da conta corrente              | Charges monthly maintenance fee for the checking account      |
| PUT  | `/contas/{id_conta}/rendimentos`   | ADMIN         | Credita rendimento mensal da conta poupança              | Credits monthly interest to the savings account      |
---

## 🔐 Regras de Acesso

- O cliente pode criar e visualizar **somente as suas próprias contas**.
- O administrador pode visualizar e excluir **todas as contas** do sistema.

---

## 💡 Observações

- Cada conta está associada a um cliente e pode ser de tipo: `CORRENTE`, `POUPANCA`, ou `INTERNACIONAL`.
- O cliente só consegue acessar suas contas autenticando-se via token JWT.

---

## 📌 Exemplos (JSON)

### Abertura de conta (CLIENTE logado)

**Requisição:**

```http
POST /contas/abrir-conta
Authorization: Bearer {token}
Content-Type: application/json

{
    "id_cliente": 1,
    "tipoConta": "corrente",
    "moeda": "BRL",
    "valorDeposito": "108.00"
}

Resposta:

{
    "id": 1,
    "numConta": "CC-6676",
    "tipoConta": "CORRENTE",
    "moeda": "BRL",
    "saldo": 108.00,
    "dataCriacao": "24-04-2025",
    "taxa": 12.00
}

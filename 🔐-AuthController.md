📄 **PT-BR | EN-US**

---

## 🇧🇷 AuthController – Descrição

Este controller é responsável por **registrar novos usuários** e **realizar login** no sistema. Tanto após o registro (signin) quanto o login, um **token JWT** é gerado e deve ser usado como `Authorization: Bearer {token}` em todas as demais requisições autenticadas.

---

## 🇺🇸 AuthController – Description

This controller is responsible for **registering new users** and **logging in** to the system. After signing in or logging in, a **JWT token** is generated and must be used as `Authorization: Bearer {token}` in all subsequent authenticated requests.

---

## 📥 Endpoints

| Método | Endpoint           | Acesso | Descrição (PT-BR)                   | Description (EN-US)                    |
|--------|--------------------|--------|--------------------------------------|----------------------------------------|
| POST   | `/auth/signin`     | PÚBLICO | Registra um novo usuário e retorna o token (login automático) | Registers a new user and returns the token (auto login)                  |
| POST   | `/auth/login`      | PÚBLICO | Autentica o usuário e retorna o token | Authenticates user and returns the token |

---

## 🧾 Regras

- Os usuários podem se registrar como `CLIENTE` ou `ADMIN`.
- O token JWT retornado deve ser incluído no cabeçalho de autorização para acessar os demais endpoints.

---

## 📌 Exemplos (JSON)

### Registro de Usuário

**Requisição:**

```http
POST /auth/signin
Content-Type: application/json

{
    "email": "jgd@gmail.com",
    "senha": "123456",
    "role": "CLIENTE"
}

Resposta:

{
    "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJkZXZAZ21haWwuY29tIiwiaWF0IjoxNzQ1NTQyMjIzLCJleHAiOjE3NDU1NDk0MjN9.5ElJ3CLrMF_SABEontXqXAVIQfhb4wp5BbbJ4pdGS48"
}

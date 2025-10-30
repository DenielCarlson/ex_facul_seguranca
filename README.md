
Este projeto é um exemplo de aplicação com autenticação e autorização integradas ao **Keycloak**.  
O objetivo é demonstrar como configurar o Keycloak, proteger endpoints e realizar requisições autenticadas de forma segura.

---

## 🚀 Descrição do Projeto

A aplicação é uma API REST desenvolvida em `Java`, com integração ao **Keycloak** para controle de acesso baseado em roles e tokens JWT.  
Ela contém endpoints públicos e protegidos para demonstrar o funcionamento do fluxo de autenticação.

---

## ⚙️ Configuração do Keycloak

## 1. Instalar e Executar o Keycloak
Você pode usar o **Docker** para subir uma instância do Keycloak rapidamente:

```bash
docker run -d \
  --name keycloak \
  -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:latest start-dev
```

Acesse o painel administrativo em:
🔗 http://localhost:8080 

Usuário: admin
Senha: admin

---

## 2. Criar um Realm

Acesse o Keycloak Admin Console.

Clique em Add Realm.

Nomeie como, por exemplo: meu-realm.

---

## 3. Criar um Client

Vá em Clients → Create.

Nomeie o cliente, por exemplo: minha-api.

Configure:

Client Protocol: openid-connect

Access Type: confidential (ou public, dependendo do fluxo)

Valid Redirect URIs: http://localhost:3000/* (ajuste conforme sua aplicação)

Salve e copie o Client Secret, se aplicável.

## 4. Criar Usuários e Roles

---

Vá em Users → Add User e crie um usuário de teste.

Defina uma senha em Credentials.

Em Role Mappings, atribua as roles (por exemplo: user, admin).

🧠 Como Rodar a Aplicação
### 1. Clonar o repositório
```bash
git clone https://github.com/DenielCarlson/ex_facul_seguranca.git
cd ex_facul_seguranca
```

### 2. Instalar dependências
```bash
mvn clean install
```

### 3. Configurar variáveis de ambiente

Crie um arquivo .env com as seguintes variáveis:

```
KEYCLOAK_URL=http://localhost:8080
KEYCLOAK_REALM=meu-realm
KEYCLOAK_CLIENT_ID=minha-api
KEYCLOAK_CLIENT_SECRET=seu-client-secret
PORT=3000
```

### 4. Rodar a aplicação
execute a aplicação em uma IDE com suporte a `Java` e `Spring Boot`.


A aplicação estará disponível em:
🔗 http://localhost:3000

🔐 Exemplos de Requisições Autenticadas
### 1. Obter Token de Acesso
```bash
curl --request POST \
  --url http://localhost:8080/realms/meu-realm/protocol/openid-connect/token \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data 'client_id=minha-api' \
  --data 'client_secret=SEU_CLIENT_SECRET' \
  --data 'grant_type=password' \
  --data 'username=usuario' \
  --data 'password=senha'
```

Exemplo de resposta:

`{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR...",
  "expires_in": 300,
  "refresh_expires_in": 1800,
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cC..."
}`

#### 2. Requisição autenticada

Use o token recebido no header Authorization:

```bash
curl --request GET \
  --url http://localhost:3000/api/protegido \
  --header 'Authorization: Bearer SEU_TOKEN_AQUI'
```
🧪 Como Testar os Endpoints
### 1. Endpoints Públicos
```bash curl http://localhost:3000/api/publico ```


✅ Deve retornar acesso liberado sem autenticação.

### 2. Endpoints Protegidos
```bash curl http://localhost:3000/api/protegido \
  -H "Authorization: Bearer SEU_TOKEN_VALIDO" 
```


🔒 Deve retornar dados apenas se o token for válido.

### 3. Testar Token Inválido
```bash curl http://localhost:3000/api/protegido \
  -H "Authorization: Bearer TOKEN_INVALIDO"
```


❌ Deve retornar erro 401 Unauthorized.

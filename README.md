# TechFit API

> **Referência interna.** Este documento descreve a API para uso da equipe. Mantenha o repositório e os ambientes de execução restritos. Este README não controla acesso nem torna o repositório ou a API privados.

## Visão geral

API REST do TechFit para cadastro e autenticação de usuários, associação entre personais e alunos e gerenciamento de treinos. A aplicação usa Java 21, Spring Boot, PostgreSQL/JPA e autenticação stateless por JWT.

Para desenvolvimento local, a URL base configurada é `http://localhost:8080`. Os exemplos usam JSON (`Content-Type: application/json`), salvo indicação em contrário. Rotas e nomes de campos respeitam maiúsculas e minúsculas conforme implementados.

## Acesso e autenticação

- Cadastro e login ficam sob `/v1/auth`.
- Nas demais rotas protegidas, envie o JWT no cabeçalho `Authorization` usando o esquema `Bearer`.
- `/v1/aluno/**` exige o papel `ALUNO`.
- `/v1/personal/**` exige o papel `PERSONAL`.
- `/v1/workout/**` exige o papel `PERSONAL` na configuração atual.
- `/v1/User/**` exige autenticação.
- A configuração atual permite acesso sem autenticação às rotas de autenticação e às rotas do Swagger/OpenAPI. Se a API for implantada fora de uma rede confiável, restrinja também o acesso à documentação e ao serviço na infraestrutura.

O campo `personal` indica o tipo de conta no cadastro e no login (`true` para personal, `false` para aluno).

## Endpoints

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `POST` | `/v1/auth/register` | Público | Cadastra um usuário |
| `POST` | `/v1/auth/login` | Público | Autentica e retorna um JWT |
| `GET` | `/v1/aluno/personal/{SharableTag}` | `ALUNO` | Consulta o personal pela etiqueta compartilhável |
| `PATCH` | `/v1/personal/aluno?Sharable={tag}` | `PERSONAL` | Associa um aluno ao personal |
| `GET` | `/v1/personal/alunos/{SharableTag}` | `PERSONAL` | Lista os alunos do personal |
| `POST` | `/v1/User/CreateProfile?Email={email}` | Autenticado | Envia uma imagem de perfil |
| `GET` | `/v1/User/GetSharableTag/{Email}` | Autenticado | Consulta a etiqueta compartilhável do usuário |
| `POST` | `/v1/workout/create` | `PERSONAL` | Cria um treino |
| `PATCH` | `/v1/workout/Edit` | `PERSONAL` | Edita um treino |
| `DELETE` | `/v1/workout/delete` | `PERSONAL` | Exclui um treino |
| `PATCH` | `/v1/workout/start/{workoutSharableTag}` | `PERSONAL` | Registra o início de um treino |
| `PATCH` | `/v1/workout/finish/{workoutSharableTag}` | `PERSONAL` | Registra a conclusão de um treino |

### Cadastro

`POST /v1/auth/register`

```json
{
  "name": "Nome do usuário",
  "email": "usuario@exemplo.com",
  "password": "<senha>",
  "personal": false
}
```

O cadastro retorna os dados do usuário e sua etiqueta compartilhável. **Observação:** o DTO de resposta atual também contém um campo `password` com o valor codificado pela aplicação. Não compartilhe essa resposta; recomenda-se remover esse campo da resposta da API.

### Login

`POST /v1/auth/login`

```json
{
  "email": "usuario@exemplo.com",
  "password": "<senha>",
  "personal": false
}
```

Resposta:

```json
{
  "Token": "<jwt>",
  "ExpirationTime": 0
}
```

Use o valor de `Token` como bearer token nas chamadas protegidas. Não registre nem compartilhe tokens reais.

### Treinos

O corpo de criação usa os campos `name`, `DayWeek`, `SharableTagUser`, `SharableTagPersonal`, `notes` e `exercises`. `DayWeek` aceita `MONDAY`, `TUESDAY`, `WEDNESDAY`, `THURSDAY`, `FRIDAY`, `SATURDAY` ou `SUNDAY`. Cada exercício pode conter `name`, `reps`, `targetTime`, `restTime` e `notes`.

```json
{
  "name": "Treino A",
  "DayWeek": "MONDAY",
  "SharableTagUser": "<etiqueta-do-aluno>",
  "SharableTagPersonal": "<etiqueta-do-personal>",
  "notes": "",
  "exercises": [
    {
      "name": "Exercício",
      "reps": 10,
      "targetTime": "",
      "restTime": "",
      "notes": ""
    }
  ]
}
```

Edição e exclusão recebem os dados do treino no corpo; o DTO de edição também define `workoutTag`. Iniciar e finalizar não recebem corpo: a etiqueta do treino vai no caminho da URL.

## Configuração e execução local

A aplicação depende de uma instância PostgreSQL e de configurações externas para conexão com o banco e assinatura/expiração dos JWTs. Configure esses valores no ambiente local ou no gerenciador de segredos; **não coloque credenciais, chaves, tokens ou dados reais neste arquivo, no Git ou em exemplos**.

Na pasta `TechFit`, execute com Maven:

```bash
mvn spring-boot:run
```

Quando disponíveis na configuração do ambiente, a documentação interativa pode ser acessada em `/swagger-ui/index.html` e o documento OpenAPI em `/v3/api-docs`.

## Cuidados para manter a referência interna

- Mantenha a visibilidade do repositório como privada e conceda acesso somente a quem precisa.
- Não inclua arquivos `.env`, credenciais, chaves JWT, tokens, dados pessoais ou dumps do banco no repositório.
- Use valores fictícios em exemplos, logs, capturas de tela e issues.
- Revise as permissões e a exposição da API e da documentação antes de qualquer implantação acessível fora do ambiente interno.

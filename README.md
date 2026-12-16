# Acolha – API (back-end)

API REST da **Acolha**, plataforma de apoio a imigrantes recém-chegados ao Brasil. A plataforma reúne guias de documentação, mapas e informações sobre direitos, e conecta imigrantes a ONGs e empresas que oferecem vagas de emprego.

Projeto desenvolvido como TCC (jul/2025 – nov/2025). **Back-end, modelagem do banco de dados e integração com o front-end: [Nicolas Vieira de Lima](https://www.linkedin.com/in/nicolas-v1eira).**

> Front-end do projeto: (https://github.com/n1kDev/Acolha-Front)

## Stack

| Camada | Tecnologias |
| --- | --- |
| Servidor e API | Node.js, Express 5, JavaScript (ES Modules) |
| Banco de dados | MySQL (`mysql2`), hospedado na nuvem com **Railway** |
| Autenticação | JWT (access token de 15 min + refresh token de 7 dias), senhas com `bcrypt` |
| Upload de arquivos | `multer` (currículos em PDF) |
| Outros | `cors`, `dotenv`, `nodemon` |

## Funcionalidades

- **Imigrantes:** cadastro, login, listagem de vagas e candidatura com envio de currículo em PDF.
- **Empresas e ONGs:** pedido de participação com aprovação pelo administrador, login, criação de vagas, lista de candidatos e total de candidatos por vaga.
- **Solicitações de suporte:** abertura de chamados com protocolo gerado (`ACOL-XXXXXX`), consulta por protocolo e resposta pelo administrador.
- **Sessão:** renovação do access token pelo refresh token. 

## Endpoints

Todas as rotas usam o prefixo `/acolha/v1`.

| Recurso | Método | Rota | Descrição |
| --- | --- | --- | --- |
| Auth | POST | `/login_usuario` | Login de imigrante |
| Auth | POST | `/login_empresa` | Login de empresa |
| Auth | POST | `/token/refresh` | Gera novo access token |
| Usuário | POST | `/add_usuarios` | Cadastro de imigrante |
| Usuário | GET | `/buscar_usuarios` | Lista usuários |
| Usuário | POST | `/delete_usuario` | Remove usuário |
| Vagas | GET | `/buscar_vagas` | Lista todas as vagas |
| Vagas | POST | `/candidatar` | Candidatura com currículo PDF (`multipart/form-data`) |
| Empresa | POST | `/add_empresa` | Pedido de cadastro de empresa |
| Empresa | GET | `/buscar_empresas` | Lista empresas |
| Empresa | PATCH | `/aprovar_empresa` | Aprova empresa |
| Empresa | POST | `/delete_empresa` | Remove empresa |
| Empresa | POST | `/criar_vaga` | Cria vaga |
| Empresa | POST | `/vagas_empresa` | Vagas de uma empresa |
| Empresa | POST | `/candidatos_vaga` | Candidatos de uma vaga |
| Empresa | POST | `/total_candidatos` | Total de candidatos por vaga |
| Solicitação | POST | `/solicitacao/criar` | Abre solicitação com protocolo |
| Solicitação | POST | `/solicitacao/minhas` | Solicitações do usuário |
| Solicitação | POST | `/solicitacao/empresa` | Solicitações da empresa |
| Solicitação | POST | `/solicitacao/protocolo` | Consulta por protocolo |
| Solicitação | GET | `/solicitacao/todas` | Todas as solicitações (admin) |
| Solicitação | POST | `/solicitacao/responder` | Resposta do admin |
| Solicitação | POST | `/solicitacao/excluir` | Exclui solicitação |

## Estrutura

```
index.js              # servidor Express e rotas
src/DAO/
  conn.js             # pool de conexão MySQL
  auth/               # geração de tokens JWT
  middleware/         # autenticação e upload de currículo
  usuario/            # acesso a dados de imigrantes
  empresa/            # acesso a dados de empresas e vagas
  solicitacao/        # chamados de suporte
  utils/              # gerador de protocolo
```

## Como rodar localmente

Pré-requisitos: Node.js 18+ e um banco MySQL (local ou Railway).

```bash
git clone https://github.com/n1kDev/Acolha-back.git
cd Acolha-back
npm install
cp .env.example .env   # preencha com os dados do seu banco
npm run dev
```

A API sobe na porta definida em `PORT`. O front-end local deve rodar em `http://localhost:5500` (origem liberada no CORS).

## Próximos passos

- Tradução do conteúdo da plataforma para outros idiomas.
- Proteger as rotas administrativas e de exclusão com o middleware de autenticação.
- Deploy da API.
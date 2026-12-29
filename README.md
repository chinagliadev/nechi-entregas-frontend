# Nechi - Controle de Entregas para Condomínios

Interface web do projeto Nechi para organizar o recebimento e o acompanhamento de encomendas em condomínios. A aplicação permite registrar entregas, acompanhar retiradas, gerenciar moradores e exportar relatórios de forma centralizada.

> **Contexto do projeto:** Nechi — Controle de Entregas para Condomínios é um projeto pessoal desenvolvido para estudo. Nechi é uma empresa fictícia criada como contexto e identidade visual do produto; não representa uma empresa ou cliente real.

> As capturas abaixo usam dados demonstrativos. Nenhuma informação real de morador é exibida.

## Funcionalidades

### Entregas

- Cadastrar uma entrega informando o morador, a plataforma, uma descrição e uma foto opcional.
- Consultar entregas em uma tabela paginada.
- Editar uma entrega enquanto ela estiver aguardando retirada.
- Visualizar a foto da entrega em tamanho ampliado.
- Registrar a retirada escolhendo o morador que recebeu a encomenda.
- Consultar por nome, CPF, bloco, apartamento, status e período.
- Exportar os resultados filtrados para uma planilha Excel.

### Moradores

- Cadastrar, consultar, editar e remover moradores por meio de remoção lógica.
- Filtrar moradores por nome, CPF, bloco e apartamento.
- Consultar todas as entregas de um morador específico.
- Pesquisar o histórico por descrição, plataforma ou pessoa que recebeu.
- Identificar na tela do histórico o status de cada entrega e a pessoa que realizou a retirada.

### Dashboard

- Acompanhar encomendas pendentes e recebidas no dia.
- Consultar entregas entregues no dia.
- Identificar entregas paradas há mais de três dias.
- Visualizar a evolução das entregas recebidas nos últimos dias.
- Consultar a distribuição das encomendas por plataforma.
- Acompanhar as últimas movimentações e a lista das entregas aguardando retirada há mais tempo.

### Usuários e sessão

- Criar uma conta.
- Entrar com e-mail e senha.
- Consultar os dados do usuário autenticado.
- Encerrar a sessão.
- Manter as rotas internas protegidas no frontend.

## Telas do sistema

### Login

Permite que o usuário da portaria entre com e-mail e senha.

![Tela de login](docs/screenshots/login.png)

### Cadastro de usuário

Permite criar uma conta para acessar o sistema.

![Tela de cadastro de usuário](docs/screenshots/cadastro-usuario.png)

### Dashboard

Apresenta os principais indicadores, gráficos, movimentações recentes e entregas paradas há mais tempo.

![Dashboard](docs/screenshots/dashboard.png)

### Consulta de entregas

Lista as entregas com foto, destinatário, plataforma, descrição, recebimento, status e dados da retirada. Também disponibiliza filtros por período e status e a exportação para Excel.

![Tela de consultas de entregas](docs/screenshots/entregas.png)

### Cadastro de entrega

Permite selecionar o morador destinatário, informar a plataforma e a descrição e enviar uma foto.

![Tela de cadastro de entrega](docs/screenshots/cadastro-entrega.png)

### Edição de entrega

Permite alterar o morador, a plataforma, a descrição e a foto de uma entrega que ainda aguarda retirada.

![Tela de edição de entrega](docs/screenshots/editar-entrega.png)

### Registro de retirada

Permite identificar o morador que está retirando a encomenda. Após a confirmação, a entrega passa a aparecer como entregue.

![Modal de registro de retirada](docs/screenshots/modal-retirada.png)

### Consulta de moradores

Exibe moradores paginados com nome, CPF, telefone, bloco e apartamento. Cada registro oferece ações para editar, remover e consultar suas entregas.

![Tela de consulta de moradores](docs/screenshots/moradores.png)

### Cadastro e edição de morador

Os formulários permitem informar nome, CPF, telefone, bloco e apartamento.

![Tela de cadastro de morador](docs/screenshots/cadastro-morador.png)

![Tela de edição de morador](docs/screenshots/editar-morador.png)

### Confirmação de remoção

Antes da remoção lógica de um morador, o sistema solicita confirmação do usuário.

![Modal de confirmação de remoção](docs/screenshots/confirmacao-remocao.png)

### Entregas de um morador

A partir da lista de moradores, o usuário pode abrir o histórico completo de um morador específico. A tela mostra a unidade, permite pesquisar entregas por texto e apresenta status, data de chegada e, quando houver, os dados da retirada.

![Histórico de entregas de um morador](docs/screenshots/historico-morador.png)

## Tecnologias

- React
- Vite
- JavaScript
- Tailwind CSS
- Axios
- React Router
- React Hook Form e Yup
- Recharts
- Headless UI
- Lucide React

## Integração com a API

O frontend espera uma API REST disponível em `http://localhost:8081`. O endereço base é configurado em `src/service/ApiAxios.jsx` e as chamadas são feitas com credenciais habilitadas para envio e recebimento do cookie JWT.

Principais integrações:

- `/auth`
- `/morador`
- `/entrega`
- `/relatorio`

## Exportação de entregas

A tela de entregas pode baixar uma planilha Excel com os registros correspondentes aos filtros aplicados. Os filtros considerados são pesquisa, bloco, apartamento, status e período.

## Execução local

### Requisitos

- Node.js
- npm
- API backend em execução

### Instalação

```bash
npm install
```

### Desenvolvimento

```bash
npm run dev
```

A aplicação será disponibilizada pelo Vite no endereço exibido no terminal, normalmente `http://localhost:5173`.

### Build de produção

```bash
npm run build
npm run preview
```

Para executar o build sem levantar o preview:

```bash
npm run build
```

## Variáveis e configuração

Confira o arquivo `src/service/ApiAxios.jsx` para ajustar a URL da API:

```javascript
const api = axios.create({
  baseURL: "http://localhost:8081",
  withCredentials: true,
})
```

Em um ambiente publicado, substitua a URL local pela URL da API de produção.

## Estrutura resumida

```text
src/
├── components/       Componentes reutilizáveis
├── pages/            Telas e formulários
├── service/          Serviços e contexto de autenticação
├── utils/            Mascaras e validações
└── assets/           Imagens e fontes
```

## Repositórios

- [Backend](https://github.com/chinagliadev/nechi-entrega-backend-api)
- [Frontend](https://github.com/chinagliadev/nechi-entregas-frontend)

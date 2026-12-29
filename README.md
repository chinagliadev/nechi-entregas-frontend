# Nechi — Controle de Entregas para Condomínios

Aplicação web para organizar o recebimento e o acompanhamento de encomendas em condomínios. A equipe pode manter os cadastros de moradores, registrar entregas e acompanhar as retiradas.

> **Contexto do projeto:**  Nechi — Controle de Entregas para Condomínios é um projeto pessoal desenvolvido para estudo. Nechi é uma empresa fictícia criada como contexto e identidade visual do produto; não representa uma empresa ou cliente real.

> As capturas de tela abaixo usam dados demonstrativos, sem informações reais de moradores.

## Funcionalidades

- Cadastro e autenticação de usuários.
- Dashboard com indicadores, movimentações recentes e entregas aguardando retirada.
- Cadastro, consulta, edição e retirada de encomendas.
- Pesquisa e filtros por destinatário, bloco, apartamento, período e status.
- Exportação de entregas para Excel.
- Cadastro, edição, pesquisa e remoção lógica de moradores.
- Histórico de encomendas por morador.

## Telas do sistema

### Login

O acesso ao sistema é feito com e-mail e senha.

![Tela de login](docs/screenshots/login.png)

### Cadastro de usuário

Novos usuários podem criar uma conta para gerenciar as encomendas do condomínio.

![Cadastro de usuário](docs/screenshots/cadastro-usuario.png)

### Dashboard

A tela inicial reúne indicadores do dia, evolução das entregas, distribuição por plataforma, movimentações recentes e encomendas paradas há mais tempo.

![Dashboard do PortaBox](docs/screenshots/dashboard.png)

### Entregas

A listagem permite consultar status, destinatário, plataforma, datas de recebimento e retirada. Também oferece filtros e exportação para Excel.

![Lista de entregas](docs/screenshots/entregas.png)

#### Cadastrar e editar entrega

O formulário permite selecionar o morador, informar a plataforma e a descrição da encomenda, além de anexar uma foto.

![Cadastro de entrega](docs/screenshots/cadastro-entrega.png)

![Edição de entrega](docs/screenshots/editar-entrega.png)

#### Registrar retirada

Antes de concluir a retirada, a equipe informa qual morador recebeu a encomenda.

![Confirmação da retirada de uma entrega](docs/screenshots/modal-retirada.png)

### Moradores

A listagem reúne os dados de contato e a unidade dos moradores. Os dados de CPF são apresentados com parte dos dígitos ocultos.

![Lista de moradores](docs/screenshots/moradores.png)

#### Cadastrar e editar morador

O cadastro reúne nome, CPF, telefone, bloco e apartamento.

![Cadastro de morador](docs/screenshots/cadastro-morador.png)

![Edição de morador](docs/screenshots/editar-morador.png)

#### Remover morador

A remoção é lógica e exige confirmação antes de ser realizada.

![Confirmação para remover morador](docs/screenshots/confirmacao-remocao.png)

#### Histórico de entregas

O histórico mostra as encomendas associadas ao morador e seus status.

![Histórico de entregas do morador](docs/screenshots/historico-morador.png)

## Tecnologias

- React
- Vite
- Tailwind CSS
- Axios

## Executar localmente

Pré-requisitos: Node.js, npm e a API backend disponível em `http://localhost:8081`.

```bash
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
```

O endereço da API está configurado em `src/service/ApiAxios.jsx`.

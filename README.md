
# Futshit

Sistema para controlar escala de jogadores, ranking e aproveitamento em partidas de futebol society.

## Visão geral

Este projeto usa Node.js + TypeScript + Express para:
- armazenar partidas em um arquivo JSON;
- calcular o ranking por presença;
- exibir o total de partidas cadastradas para todos os jogadores;
- calcular o percentual de aproveitamento do jogador sobre o total de partidas registradas;
- permitir cadastro e edição de escalas pelo painel administrativo.

## Funcionalidades

- Ranking público em página web
- Colunas:
  - posição
  - jogador
  - botão para ver o jogo
  - pontos
  - quantidade total de partidas cadastradas
  - aproveitamento em %
- Total de partidas no sistema
- Campo do último jogo registrado
- Painel administrativo para adicionar e editar partidas
- Persistência dos dados em `src/data/jogadoresEscalados.json`
- Login simples para acesso ao painel administrativo
- API REST para leitura e gravação de dados

## Estrutura do projeto

```text
futshit/
├── src/
│   ├── data/
│   │   └── jogadoresEscalados.json
│   ├── public/
│   │   ├── index.html
│   │   └── admin/
│   │       └── index.html
│   └── index.ts
├── scripts/
│   └── copy-static.js
├── .gitignore
├── package.json
├── tsconfig.json
├── README.md
└── dist/   # gerado pelo build
```

## Pré-requisitos

- Node.js 18+ recomendado
- npm
- Git (opcional, para versionamento)

## Instalação

Na raiz do projeto:

```bash
npm install
```

## Como executar

Este projeto foi configurado para rodar no mesmo ambiente de produção, inclusive quando usado localmente.

```bash
npm run dev
```

ou

```bash
npm start
```

Em ambos os casos, o comando:
- gera o build;
- copia os arquivos públicos e de dados;
- inicia o servidor em modo `NODE_ENV=production`;
- usa a mesma estrutura da aplicação de produção.

A aplicação roda em:

- http://localhost:8080

Se a variável de ambiente `PORT` estiver definida, o servidor usa esse valor em vez da porta padrão.

## Acesso ao painel administrativo

No navegador, acesse:

- http://localhost:8080/admin/

A autenticação do painel é feita no backend e as credenciais ficam configuradas no próprio servidor. Não exponha credenciais em arquivos públicos ou repositórios compartilhados.

## Uso do sistema

### 1. Cadastrar uma partida

No painel administrativo:
- informe a data;
- informe o campo;
- a lista padrão de jogadores já vem preenchida no campo de texto;
- remova quem não participou e adicione suplentes, um por linha.

O sistema salva a informação em `src/data/jogadoresEscalados.json`.

### 2. Ver o ranking

A página inicial exibe o ranking e calcula:
- pontos por presença;
- quantidade total de partidas cadastradas para todos os jogadores;
- aproveitamento percentual = (presenças do jogador / total de partidas) × 100.

### 3. Editar dados

O administrador também pode:
- editar uma partida existente;
- excluir uma partida cadastrada;
- alterar o campo;
- editar livremente a lista de jogadores, incluindo suplentes.

## API disponível

### `GET /api/jogos`
Retorna todas as partidas cadastradas.

### `POST /api/jogos`
Cria uma nova partida.

Body esperado:

```json
{
  "data": "2026-08-15",
  "campo": "Bordon",
  "listaTexto": "Jogador A\nJogador B\nJogador C"
}
```

### `GET /api/jogos/:id`
Retorna uma partida pelo ID.

### `PUT /api/jogos/:id`
Atualiza uma partida existente pelo ID.

### `DELETE /api/jogos/:id`
Exclui a partida cadastrada pelo ID.

### `GET /api/ranking`
Retorna o ranking calculado com:
- `nome`
- `pontos`
- `qtdeJogos` (total de partidas cadastradas para todos os jogadores)
- `aproveitamento` (percentual de presença do jogador sobre o total de partidas)

## Arquivo de dados

O arquivo persistente é:

```text
src/data/jogadoresEscalados.json
```

Ele guarda as partidas no formato:

```json
[
  {
    "id": 1,
    "data": "2026-07-18",
    "campo": "Bordon",
    "lista": [
      "Dalton",
      "Igor",
      "Thiago"
    ]
  }
]
```

## Segurança

- mantenha o arquivo de dados protegido;
- não publique segredos no repositório;
- não exponha credenciais em páginas públicas;
- faça backup do JSON antes de operações em massa.

## Deploy

Para publicar em plataformas como Railway, Render ou VPS:

```bash
npm install
npm run build
npm start
```

Configure a variável de ambiente `PORT` conforme a plataforma e use o ambiente de produção com `NODE_ENV=production` quando necessário.

## Observação

O arquivo `dist/` é gerado na build e pode ser ignorado em controle de versão quando necessário, conforme o `.gitignore` do projeto.


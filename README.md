# ConectaDoa

Sistema web de gestão de doações para uma ONG. Projeto do PIE II (Atividade 1): esqueleto com Vite+, API Express e página que exibe o status da API.

## Requisitos

- [Vite+](https://vite.plus) (`vp`) instalado
- Git

## Como rodar

1. Clone o repositório e entre na pasta:

```bash
git clone https://github.com/SEU-USUARIO/conectadoa.git
cd conectadoa
```

2. Instale as dependências:

```bash
vp install
```

3. Crie o arquivo `.env` a partir do exemplo:

```bash
cp .env.example .env
```

4. Em um terminal, inicie a API:

```bash
vp run api
```

5. Em outro terminal, inicie o frontend:

```bash
vp dev
```

6. Abra http://localhost:5173. A página deve mostrar **Status da API: ok**.

## Rotas da API

- `GET /api/health`: retorna o status da API em JSON.

## Estrutura

- `server/index.js`: API Express
- `src/main.js`: frontend
- `vite.config.ts`: configuração do Vite+ (proxy `/api` para a porta 3000)
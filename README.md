# Catálogo de produtos em React

**Português** · [English](README.en.md)

Página única em React que lista os produtos de uma API REST, permite pesquisar por nome e mostra os detalhes sem recarregar. Atividade da disciplina de Desenvolvimento e Integração de Aplicações Web (DIAW), da PUC Minas.

![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Funcionalidades

- Lista de produtos carregada da API
- Pesquisa por nome, com filtro imediato
- Detalhes do produto sem trocar de página
- Mensagens de carregamento e de erro

## Tecnologias

| Camada | Escolha |
|---|---|
| Interface | React 19 |
| Build | Vite |
| Lint | oxlint |
| API | [DIAW-RESTfulAPI-NodeJS](https://github.com/maria-brito15/DIAW-RESTfulAPI-NodeJS) |

## Como executar

```bash
git clone https://github.com/maria-brito15/atividade-react-diaw.git
cd atividade-react-diaw
```

Copie o `.env.example` para `.env` e escolha a API em `VITE_API_URL`:

| API | Valor |
|---|---|
| Publicada no Render | `https://diaw-restfulapi-nodejs.onrender.com` |
| Local | `http://localhost:3000` |

```bash
npm install
cp .env.example .env
npm run dev
```

A lista de produtos exige login. Crie um usuário em `http://localhost:5173/register` ou entre em `http://localhost:5173/login`, e depois abra `http://localhost:5173`.

A API no Render hiberna quando fica sem uso e pode levar cerca de um minuto para responder. Se aparecer "Erro HTTP 502", espere e recarregue a página.

## Estrutura do projeto

```
src/
├── App.jsx        # estado da aplicação e chamadas à API
├── components/    # Header, ProductSearch, ProductList, ProductCard, ProductDetails
├── services/      # productsApi.js
└── data/          # produtos locais usados na primeira parte da atividade
vite.config.js     # proxy para a API
docs/TESTES.md     # testes manuais
```

## Como funciona

Todo o estado fica no componente `App`, o único que fala com a API. Os dados descem por props e os eventos sobem por funções recebidas por props:

```
App
├── Header
├── ProductSearch      # avisa o App quando o texto muda
├── ProductList
│   └── ProductCard    # avisa o App ao clicar em "Ver detalhes"
└── ProductDetails     # aparece quando há um produto selecionado
```

O servidor do Vite encaminha as chamadas para a API e remove o atributo `Secure` do cookie de login. Assim, a autenticação funciona em `localhost`, sem erro de CORS.

## Testes

Os testes são manuais e estão descritos em [`docs/TESTES.md`](docs/TESTES.md).

---

Desenvolvido por [Duda P. Brito](https://dudabrito.netlify.app/)

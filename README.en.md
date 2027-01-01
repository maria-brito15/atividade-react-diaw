# React product catalog

[Português](README.md) · **English**

A React single-page app that lists products from a REST API, lets you search by name and shows details without reloading. Assignment for the Web Application Development and Integration course (DIAW) at PUC Minas. The interface is in Portuguese.

![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Features

- Product list loaded from the API
- Search by name, with instant filtering
- Product details without leaving the page
- Loading and error messages

## Tech stack

| Layer | Choice |
|---|---|
| Interface | React 19 |
| Build | Vite |
| Lint | oxlint |
| API | [DIAW-RESTfulAPI-NodeJS](https://github.com/maria-brito15/DIAW-RESTfulAPI-NodeJS) |

## Getting started

```bash
git clone https://github.com/maria-brito15/atividade-react-diaw.git
cd atividade-react-diaw
```

Copy `.env.example` to `.env` and choose the API in `VITE_API_URL`:

| API | Value |
|---|---|
| Hosted on Render | `https://diaw-restfulapi-nodejs.onrender.com` |
| Local | `http://localhost:3000` |

```bash
npm install
cp .env.example .env
npm run dev
```

The product list requires login. Create a user at `http://localhost:5173/register` or sign in at `http://localhost:5173/login`, then open `http://localhost:5173`.

The API on Render sleeps when idle and can take about a minute to respond. If you see "Erro HTTP 502", wait and reload the page.

## Project structure

```
src/
├── App.jsx        # application state and API calls
├── components/    # Header, ProductSearch, ProductList, ProductCard, ProductDetails
├── services/      # productsApi.js
└── data/          # local products used in the first part of the assignment
vite.config.js     # proxy to the API
docs/TESTES.md     # manual tests (in Portuguese)
```

## How it works

All state lives in the `App` component, the only one that talks to the API. Data flows down through props and events flow up through functions received as props:

```
App
├── Header
├── ProductSearch      # tells App when the text changes
├── ProductList
│   └── ProductCard    # tells App when "Ver detalhes" (see details) is clicked
└── ProductDetails     # shown when a product is selected
```

The Vite server forwards calls to the API and removes the `Secure` attribute from the login cookie. This lets authentication work on `localhost` without CORS errors.

## Tests

Tests are manual and described in [`docs/TESTES.md`](docs/TESTES.md), in Portuguese.

---

Developed by [Duda P. Brito](https://dudabrito.netlify.app/)

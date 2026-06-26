# Frontend

> Interface de gerenciamento de produtos construída com Angular e backend de API falsa com `json-server`.

## 🚀 Sobre o projeto

Este projeto faz parte de uma aplicação Angular que consome um backend falso para gerenciar produtos. A pasta `frontend/` contém a aplicação Angular e a pasta `backend/` contém o servidor mock de API baseado em `json-server`.

### Tecnologias principais

- Angular 13.2.7
- Angular CLI 13.2.6
- Angular Material 13.3.0
- Angular CDK 13.3.0
- RxJS 7.5.5
- TypeScript 4.5.2
- Zone.js ~0.11.4
- json-server 0.17.0 (backend)

## 📦 Bibliotecas usadas

- `@angular/material` - componentes UI prontos para uso
- `@angular/cdk` - toolkit de componentes do Angular Material
- `angular-material` - biblioteca adicional para estilos e componentes compatíveis
- `rxjs` - programação reativa para eventos e requisições
- `json-server` - servidor REST falso para desenvolvimento local

## 🧩 Estrutura do projeto

- `src/app/components/product/` - CRUD de produtos
- `src/app/views/` - telas da aplicação (home, product-crud)
- `src/app/directives/` - diretivas personalizadas
- `src/app/components/template/` - header, footer e navegação
- `backend/db.json` - dados mock utilizados pelo `json-server`

## 💻 Como executar localmente

### 1. Pré-requisitos

- Node.js instalado (recomenda-se Node 14 ou 16 para Angular 13)
- npm disponível no terminal

### 2. Instalar dependências

No terminal, primeiro instale as dependências do backend:

```bash
cd "c:\Users\Dragão\Documents\Projetos\Angular-9\backend"
npm install
```

Depois instale as dependências do frontend:

```bash
cd "c:\Users\Dragão\Documents\Projetos\Angular-9\frontend"
npm install
```

### 3. Executar o backend

No terminal dentro de `backend/` execute:

```bash
npm start
```

Isso inicia o `json-server` e serve o arquivo `db.json` como uma API REST.

**URL do backend:**

- `http://localhost:3001`

> Se o comando do `package.json` não funcionar, use:
> `npx json-server --watch db.json --port 3001`

### 4. Executar o frontend

No terminal dentro de `frontend/` execute:

```bash
npm start
```

Se você não tiver o `ng` instalado globalmente, use:

```bash
npx ng serve
```

**URL do frontend:**

- `http://localhost:4200`

## 📌 Observações importantes

- Abra dois terminais separados: um para o backend e outro para o frontend.
- O frontend consome a API do backend em `localhost:3001`.
- Qualquer alteração no código do Angular será recarregada automaticamente pelo `ng serve`.

## 📚 Referências

- [Angular CLI](https://angular.io/cli)
- [json-server](https://github.com/typicode/json-server)

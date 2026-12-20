# Extract-Images

App em Node.js que baixa as imagens de uma página: você cola uma URL, o servidor lê o HTML, pega cada `<img>`, salva
os arquivos em `public/urls/` e guarda a lista no MongoDB. A interface (Vue + Socket.IO) mostra as URLs já
processadas, da mais nova para a mais antiga.

## Recap (2020)

- Todo o código é de 13/07/2020: a primeira versão com Express, Pug, Socket.IO, Cheerio e Mongoose, a limpeza das
  imagens baixadas de dentro do git (`public/urls/*` no `.gitignore`) e um ajuste na montagem da URL das imagens.
- Depois disso só vieram PRs automáticos do Dependabot (2020 a 2022), a maioria ainda aberta.
- **Estado:** parado, sem commits desde 13/07/2020.

## Stack

- Node.js com Express 4 e views em Pug
- Socket.IO 2 para o pedido de extração e a atualização da lista
- Axios + Cheerio para baixar a página e achar as imagens
- MongoDB via Mongoose (conexão fixa em `mongodb://localhost:27017/test`, em `db/url.js`)

### Pre-requisitos:
* nodejs & mongodb

### Instalação:
```ssh
  $ git clone https://github.com/chakra-gold/extract-images.git
  $ cd extract-images
  $ npm install
  $ mkdir -p public/urls
  ```

A pasta `public/urls/` fica fora do git e precisa existir antes da primeira extração. O servidor sobe na porta 3000
(ou na `PORT` do ambiente).

#### Development
```ssh
  $ npm i -g nodemon
  $ npm install
  $ nodemon bin/www
  ```
#### Production
```ssh
  $ npm i -g pm2
  $ npm install
  $ pm2 start bin/www
  ```

Também dá para subir com `npm start` (`node ./bin/www`).

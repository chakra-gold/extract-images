# Changelog

Todas as mudanças relevantes deste projeto ficam registradas aqui.

Formato: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). O projeto não tem versões nem tags; as entradas
são agrupadas por data.

## [2020-07-13]

### Adicionado

- Primeira versão: servidor Express com views em Pug, página com campo de URL (Vue) e Socket.IO para pedir a extração
  e receber a lista atualizada.
- Extração das imagens com Axios e Cheerio: cada `<img>` é baixada para `public/urls/` com nome pelo SHA-1 da URL de
  origem, e o MongoDB guarda o endereço do site e a lista de imagens.

### Alterado

- Imagens baixadas saem do repositório: `public/urls/*` entra no `.gitignore`.

### Corrigido

- A URL de cada imagem passa a ser montada a partir da origem da página (protocolo e domínio), e a imagem só entra
  na lista depois de baixada; erros de download não derrubam mais a extração (`bin/socket.js`).

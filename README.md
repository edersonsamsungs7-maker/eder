# Eder — Utilitário M3U

Este repositório contém um utilitário Node.js (CLI) para buscar e analisar playlists M3U (EXTM3U / EXTINF). O objetivo inicial é oferecer uma ferramenta simples que leia uma playlist a partir de uma URL ou de um arquivo local e gere uma saída em JSON ou CSV.

Status
- Repositório vazio — este commit adiciona apenas o README.md como commit inicial.

Próximos passos planejados
1. Adicionar um parser M3U (m3u-parser.js) que transforme #EXTINF e URIs em objetos JSON.
2. Adicionar um script CLI (index.js) para buscar/ler playlists e exportar JSON/CSV.
3. Adicionar package.json, .gitignore, testes básicos e workflow CI.

Como colaborar / executar localmente
- Clone este repositório:
  git clone git@github.com:edersonsamsungs7-maker/eder.git
  cd eder

- Quando eu adicionar os arquivos do parser/CLI, você poderá rodar:
  npm install
  node index.js <source> --out playlist.json

Se quiser que eu prossiga agora e crie a branch add-m3u-parser com os arquivos (parser, CLI, package.json, CI), responda "pronto" e eu criarei a branch e o PR contendo os arquivos propostos.

Licença
- MIT

Autor: edersonsamsungs7-maker

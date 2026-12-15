# ARC Futsal

Site dos torneios de futsal da ARC (Associação Reino de Cristo), publicado em
https://chibs123.github.io/arc-futsal/

- `index.html` é o site (página única). É editado diretamente neste repositório; ao fazer push para `main`,
  o GitHub Pages republica em 1 a 2 minutos.
- Os dados (equipas, jogos, classificações, notícias, etc.) vêm em tempo real da folha Google
  "ARC - Torneios (base de dados)", lida por um Apps Script. Se o script falhar, o site tenta ler a folha diretamente.
  A última versão lida fica guardada no aparelho, para o site abrir logo.
- `og-image.png` (imagem ao partilhar o link), `apple-touch-icon.png`, `favicon.ico` e `icon-512.png` são as imagens de partilha e ícones do site.
- App instalável (PWA): `manifest.webmanifest`, `sw.js` e os ícones `icon-192.png` / `icon-maskable-*.png`.
- O site não pode conter dados pessoais dos inscritos (telemóveis, nº de documento, datas de nascimento).

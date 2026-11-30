# Acessflow · site

Landing page da Acessflow: inscrições, QR Code pelo WhatsApp, controle de acesso e relatórios para eventos.

**No ar:** https://acessflow-site.vercel.app

## Como rodar

Site estático, sem build. Na pasta do projeto:

```bash
python3 -m http.server 5180
```

e abra http://localhost:5180.

## Estrutura

- `index.html`: a página inteira (HTML, CSS e JS no mesmo arquivo)
- `assets/images/`: foto da abertura, imagens do "Como funciona", fundos e QR Code
- `assets/logo/`, `assets/favicon/`, `assets/social/`: marca, ícones e imagem de compartilhamento
- `assets/fonts/` e `assets/css/fonts.css`: fonte Blauer Nue
- `assets/css/tokens.css`: cores, degradês, tipografia e raios da marca
- `brand-guide.html`: guia rápido da identidade visual

## Paleta

#061210 preto · #027E54 verde · #03E497 verde neon · #02BB7C verde médio · #EEF3F1 seção clara

## Publicar

```bash
npx vercel deploy --prod --yes
```

O `.vercelignore` deixa de fora os arquivos de trabalho.

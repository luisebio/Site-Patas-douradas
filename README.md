# Site Patas Douradas

Site institucional da **Patas Douradas Resort, Creche e Hotel Pet**, em Três Figueiras, Porto Alegre/RS.

Página única em HTML e CSS puros, sem etapa de build. Basta abrir o `index.html` ou hospedar a pasta em qualquer serviço estático (GitHub Pages, Netlify, Vercel, Hostinger etc.).

## Estrutura

```
index.html   página completa (HTML, CSS e JS inline)
img/         fotos otimizadas usadas no site
```

## Seções

Topo com CTA para WhatsApp, serviços (creche, hotel, banho e tosa), como é o dia na creche, diferenciais, história das fundadoras, avaliações do Google, galeria, dúvidas frequentes, endereço e botão flutuante de WhatsApp no celular. Inclui meta tags de SEO e dados estruturados LocalBusiness.

## Publicar com GitHub Pages

Settings → Pages → Source: `Deploy from a branch` → branch `main`, pasta `/ (root)`.

## Pendências antes de publicar

- Trocar as fotos pelas atuais do espaço em Três Figueiras (as atuais são da inauguração de 2022, no endereço antigo).
- Pedir autorização ou substituir `img/playroom.jpg` e `img/playground.jpg` (fotos do Jornal do Comércio).
- Confirmar com a cliente: grade de horários, Instagram, logo em arquivo, preços/planos e se piscina, academia e táxi pet continuam no endereço novo.
- Substituir o cartão de mapa por um iframe do Google Maps.
- Usar URL absoluta em `og:image` depois de definir o domínio.
